# MPPT buck converter

## Buck topology exploration below 12V solar (2026-07-04)

- Root cause of the <12V dead zone: 78L12 (U6, ~1.7V dropout) feeding LM5109B (U5,
  UVLO ~6.7V) means Q1's gate rail collapses with the panel; the buck topology itself
  is fine down to ~5V. Full findings in BUCK-TOPOLOGY-REPORT.md, sims in sim-topologies/.
- The ngspice MCP server (https://github.com/gtnoble/ngspice-mcp) has no harness
  registration here; drove it over stdio JSON-RPC with sim-topologies/mcp_ngspice.py
  (initialize -> loadCircuit -> runSimulation -> meas parsed from the stdout:// resource).
- ngspice gotchas hit: vector names in getVectorData are bare node names ("g", "l1#branch");
  interpolation points must stay strictly inside the time range; long-running shared
  sessions occasionally abort a tran (all-zero meas) - sweep.py retries with a nudged duty
  and switches to method=gear + itl4=100; caps holding derived rails need explicit IC=
  under "tran ... uic" or the rail never forms within the sim window (zener rail bug).
- Sim modeling choice: battery as EMF+Rint (3.9V + 0.15R) with duty bisection to 1A charge
  makes topologies comparable; charge current is hyper-sensitive to duty so never compare
  at fixed duty. Small-signal clamp diodes must not reuse power Schottky models (350pF
  CJO wrecked the PMOS level-shifter edges).
- Wio-E5 library extraction: the symbol actually used by the schematic is the copy EMBEDDED
  in buck-converter-real.kicad_sch lib_symbols, which diverged from the standalone
  wio-e5.kicad_sym (different body/pin layout, pin 3 renamed PB13->PA13). Its footprint
  (LoRa-E5:LoRa-E5) resolved via the GLOBAL fp-lib-table to a downloaded copy of Seeed's
  OPL_Kicad_Library -- fragile. Both Wio-E5 and Wio-E5-LE footprints there are byte-identical. Self-contained
  copy now in wio-e5-lib/ built from the embedded symbol (Reference normalized U3->U,
  Footprint repointed to wio-e5:LoRa-E5).

## Q2 PMOS async buck simulation (2026-08-12)

Report: Q2-PMOS-BUCK-SIM.md. Sims in `sim-q2-pmos/`.

- kicad-cli 9.0.8 still cannot read the v10 schematic, and the KiCad MCP netlist
  export goes through the same binary. Workaround that finally worked: parse the
  .kicad_sch s-expressions directly and rebuild nets from geometry (union-find over
  wire endpoints, pins matched onto segments). Two traps in that parser, both of
  which silently produce all-singleton nets rather than an error:
  1. a symbol pin's `at` IS the connection point - do NOT extend it by `length`
     toward the body, or every pin misses its wire by one pin-stub;
  2. multi-unit symbols (MBT3946DW1T1) list every unit's pins under `lib_symbols`
     as `<name>_<unit>_<style>`; filter by the instance's `(unit N)` or units get
     merged and collectors land on two nets at once.
  Sanity check before trusting the output: net-size histogram. If almost everything
  is a singleton the geometry is wrong, not the schematic.
- ngspice sign convention that cost a whole sweep: a voltage source's branch current
  is positive flowing INTO its + terminal, so charging the battery model gives
  positive i(vb). Negating it made the duty bisection chase the wrong direction and
  peg at its upper bound. Bisection drivers should warn when the result lands on a
  search bound instead of silently reporting it as a solution.
- Do not compare buck variants at fixed duty here: this drive's turn-off delay means
  commanded duty and delivered SW duty differ by 2x, so "duty" is not a shared axis
  between variants. Bisect to a fixed charge current, then report SW duty separately
  (v(sw) average / Vin) as the honest comparison.
- Modeling choice: all four drive defects are `.param` switches in q2_buck.spice
  (rd8 / rlrg / rzen / r54 / rb) with 1m = fitted and 1G = removed, so variants are
  one substitution rather than five netlist copies. Cheaper than .if blocks and it
  keeps a single source of truth for the power stage.
- The as-drawn stage draws ~2 W and never switches, so its "SW duty" figure is
  meaningless - v(sw) just sits at the battery voltage through the inductor. Guard
  against reporting that number as a duty cycle.
- Self-review caught a methodology error worth remembering: the first R54 comparison
  was run at FIXED duty, which put every row at a different charge current (0.5 A to
  12 A) and made efficiency look like it swung 8 points with R54. Re-run with duty
  bisected to a constant 1 A, efficiency is flat at 88.2-88.9 % across 1k-10k. The
  fixed-duty artifact nearly produced a recommendation justified by the wrong reason.
  Same rule as the 2026-07-04 batch, violated anyway: bisect to constant output, then
  compare. It is easy to forget when sweeping a drive component rather than a topology.
- What actually sizes R54 is the low-duty floor, not efficiency: turn-off delay is
  R54 x C(node) with C(node) ~20 pF (BJT Cje + Q3 Coss + stray). Floor at 24 V is
  0.07 A at 4.7k, 0.14 A at 10k, 0.35 A at 22k, 3.8 A at 47k. Pick for margin against
  C(node) uncertainty - it is the least certain number in the model.

## Q2 stage review after the user's gate-drive rework (2026-08-12 19:01)

- Zener rail now built from D1 (BZT52Bxx) + R57 10k + C24 1uF with Q1's PNP collector
  on it; R54 4.7k 1206; SS56 (D8) correctly in the freewheel slot. Those are right.
- R56, the SERIES GATE resistor, was raised 22R -> 2.2k. With Ciss 870pF that is a
  ~1.9us gate time constant in a 10us period: Vgs only reaches -3.19V, efficiency
  falls to 55%, and ~3W lands in Q2. -3.19V is inside the part's own Vgs(th) spread
  (-1.9/-2.7/-3.5V), so a worst-case device would barely conduct. The base resistor
  Rb belongs between Q3's drain and the BJT bases and is a NEW part - it is not R56.
- Adding Rb without fixing R56 changes nothing about Vgs (55% -> 56.8%). The two fix
  different mechanisms; both are needed. Together: 88.9% at 1A, Vgs -9.97V.

## Buck re-check against the 22:54 schematic (2026-08-12)

- R56 is back to 22R and C11/C20 now specify 50V, so those are closed.
- **Q2 symbol/part pin mismatch.** Schematic uses `Transistor_FET:SUD08P06-155L`
  (pin1=G, 2-4=S, 5=D) for an MCAC054P10Y-TP, whose DFN5060 pinout is 1-3=S, **4=G**,
  5-8=D. Gate would land on a source pad. Third instance of this failure mode on this
  board after U4 (ZXTR2012K) - the rule is: whenever a symbol is borrowed from a
  different part family, diff the pin numbering against the datasheet before routing.
- Q2's footprint `buck-forest:NTTFS5C680NLTAG` is a 3.05x3.05mm body (onsemi NTTFS =
  3.3mm package, correct for what it was drawn for) but MCAC054P10Y is DFN5060 5x6mm,
  and the footprint's drain pad is 0.42x0.42mm with no tab. Check F.Fab extents, not
  the footprint NAME, when validating a land pattern.
- Q2 only dissipates ~6mW here (1A, 43mohm, D=0.13). The 25A DFN5060 is heavily
  over-specified; right-sizing to a small PMOS on an existing trusted footprint is
  less risk than drawing a DFN5060 land pattern.
- L6 swapped to Bourns SRN6045TA-330M: 33uH but **145 mohm DCR** (was 58 mohm on the
  HCM1A1305V3-330-R), Isat 2.5A, Irms 1.8A. Costs 1.8 efficiency points -> 87.1% at
  1A. Ipk 1.57A gives 1.6x Isat margin at a 1A setpoint; a 2A setpoint would exceed it.
  Deck now has `.param rl6` so the inductor can be swapped without editing the netlist.
- R54's value string says "4.7k 1206" but its assigned footprint is still R_0603. Value
  text is not a footprint - the 121mW at 100% duty needs the real 1206 land pattern.

## Buck re-check against the 02:35 2026-08-14 schematic

- Resolved this round: R56 22R, C11/C20 50V, D1 -> BZT52B12 (12V 500mW), R54 -> real
  1206 footprint, Q2 -> correct DFN5060 land pattern, Q1/Q3 given real MPNs. PCB largely
  re-synced (355 pins match); C24 and C32 still absent from the board.
- **R58 2.2k was added base-node-to-GND instead of in series.** R54 4.7k + R58 2.2k then
  divide the base node down to ~7.6V when Q3 is off, so the NPN can never pull the gate
  up to the source: Vgs stays -12..-13V and Q2 is permanently ON (I(L6) flat 45A, zero
  ripple, PWM does nothing). Series position is Q3.D -> R58 -> Q1.B1/B2. Value was right,
  only the position wrong. Second time a recommendation landed on the wrong element
  (first was Rb -> R56); when recommending a NEW series part, say explicitly which two
  nets it separates, because "add 2.2k at the base node" reads as "to ground".
- Q2's footprint is now correct but the SYMBOL still has G on pin 1 while MCAC054P10Y has
  G on pin 4. Fixing a footprint does not fix a symbol pin-number mismatch. Verified the
  footprint independently: pad numbering is the datasheet top view rotated 180 deg (upper
  row 4,3,2,1; lower row 5,6,7,8), tab 4.42x3.81 matches the MCC land pattern, so pad 4
  really is the gate.
- The two remaining faults are opposite in sign - R58 jams Q2 on, the symbol jams it off
  - so fixing either alone still gives a non-working converter. Worth stating explicitly
  when reporting multiple blockers.
- Extractor now lives at `sim-q2-pmos/kicad_netlist.py` (survives scratchpad wipes) with
  `--crosscheck board.kicad_pcb`. Current disagreement count is 1: U10.2/U10.5/U11.3/
  U11.5 are NC pins grounded on the PCB but floating in the schematic.

## Buck re-check against the 16:43 2026-08-16 schematic

- R58 is now correctly in series (Q3.D -> R58 -> Q1.B1/B2). Permanent-ON fault gone.
- R54's pull-up landed on the BASE node rather than on Q3's drain, i.e. the mirror of
  the reference Option B arrangement. Simulated both: as-drawn is marginally BETTER
  (87.7% vs 87.3%, Q3 peak 9.5mA vs 14.3mA) because the R54/R58 divider limits Q3's
  current and R54 drives turn-off directly without working through R58. Needs duty 0.147
  vs 0.135 for the same 1A. Leave it alone - looked wrong, measured better. Worth
  simulating "wrong-looking but plausible" arrangements before asking for a rework.
- Q2's symbol is STILL Transistor_FET:SUD08P06-155L with G on pin 1 while the
  MCAC054P10Y has G on pin 4. Now confirmed from the routed PCB, not just inferred:
  Net-(Q2-G) lands on pad 1 at (+1.905,-3.360) while Solar In goes to pads 2/3/4. Pad 4
  sits on the same side as pad 5, matching the datasheet's pin4-adjacent-to-pin5, so
  pad 4 is the physical gate. The `fn=G_1` pinfunction strings in the PCB come FROM the
  symbol and are not independent evidence - only pad geometry vs the datasheet is.
- Low-duty controllability of the current arrangement: 0.05A at duty 0.01, 0.09 at 0.03,
  0.19 at 0.06, 0.34 at 0.10. Smooth, no dead zone.
- Recurring process trap: after `cd` into a subdirectory in one Bash call, later calls
  inherit that cwd and relative paths silently write/read the wrong place. Use absolute
  paths for anything touching repo files.
