# Board reviews

## Full board audit (2026-08-08)

Report: claude.ai artifact "Forest Sensor Platform - Design Review".
Sims in a local `sim-audit` directory outside this repo.

- U4 ZXTR2012K is drawn with the `Regulator_Linear:AMS1117CD-2.85` symbol (pin2=VO,
  pin3=VI). Wrong part convention: the ZXTR2012K is TO252-3L with the **tab as VIN**
  (datasheet calls it "the exposed VIN pad"). KiCad `TO-252-2` puts pad 2 on the tab,
  so VIN/VOUT are swapped in both schematic and layout. No 12V rail -> IRS2104 under
  UVLO -> buck never switches. Root cause worth remembering: reusing a regulator symbol
  from a different part family silently remaps the tab.
- Board output is a 4-cell NiMH pack (~4.8-6.0V), NOT the 12V the earlier sim campaign
  in this repo assumed. Evidence: 47uF/10V output caps, /2 feedback divider into a 3.3V
  ADC, and six downstream 6.0V-abs-max ICs. Duty is 0.24 not 0.50, so the old 97.8%
  figure does not transfer - measured 94.4% at 2A at the real operating point.
- The <12V charging goal is still not met. ZXTR2012K needs 15V in for regulation
  (internal 150k starves the base); modelling its published topology and sweeping the
  unspecified beta gives an IRS2104 start threshold of 12.7-16.9V of panel at 100kHz,
  and 15-24V at 200kHz. Same dead zone as the old 78L12+LM5109B, different mechanism.
  Fix that also gains 1.1-1.6 efficiency points: MIC4605 (5.5-16V supply) fed from the
  5V boost rail, so gate drive stops depending on panel voltage at all.
- Both R33 and R34 are 0 ohm with no DNP anywhere in the design -> +3.3V shorted to +5V
  through the J7 sensor-supply pin. Check DNP flags whenever a "Choose" option is drawn
  as two parallel 0R parts.
- ngspice gotchas hit this round: `foreach` does not substitute `$k` inside `v(x$k.node)`
  - unroll the loop instead. `buck.inc` hardcodes `ic=12` on Cout and `ic=2` on L, which
  fights any other Vout; `sim-audit/buck_audit.inc` is a copy with those parameterised
  (vbic/ilic) so the originals stay untouched.
- pdftotext handles TI/Diodes datasheets fine, but ST and WCH block curl and WebFetch.
  Zephyr's `hal_stm32` pinctrl dtsi is a good text substitute for ST AF/ADC tables:
  confirmed PB13=ADC_IN0, PB14=ADC_IN1, PA10=ADC_IN6, PB10=TIM2_CH3, SPI1 on PB3/4/5.

## Re-review after the regulator/driver/FET rework (2026-08-09, commit 0c86285)

- 12V rail is now LV2862XDDC (4-60V buck) + L4 22uH, feedback 147k/10k -> 0.765*(1+147/10)
  = 12.01V. Wiring verified pin by pin against TI's datasheet; R49 1M meets their ">=100k on
  SHDN" note. Driver is now MIC4605 (5.5-16V, adaptive deadtime).
- **Min panel voltage now ~6.5V, down from 12.7-16.9V.** The LV2862 runs to 96% duty with an
  internal CB-refresh circuit for light load/dropout, so below regulation the rail just tracks
  0.96*Vpanel and the MIC4605 keeps driving to its UVLO (4.0/4.4/4.9V falling). The floor is no
  longer the gate rail - it is the MAIN buck's duty ceiling, because unlike the LV2862 the
  MIC4605 has no internal bootstrap refresh; CB only charges while the low side is on.
  **Firmware must clamp duty to ~90%** or the high-side drive starves at low panel voltage.
- ngspice trap worth remembering: simulating the MIC4605 as a *fixed* 20ns deadtime gives 86%
  efficiency - that is model shoot-through, not a prediction (same effect as the old batch 4).
  Adaptive deadtime waits for actual turn-off then adds <20ns, so it cannot land there. Sweeping
  40/60/80/120/200ns gives a flat 95.1-95.4% plateau; quote the plateau (~95.2% at 24V).
  Gain over the IRS2104 is +0.9 pts at 24V, +1.6 at 36V.
- MIC4605 variant matters and the BOM must say **MIC4605-2YM**: on the -2 SOIC pin5=PWM and
  pin6=NC (schematic grounds pin6, which is fine). On the -1, pin5=HI and pin6=LI, so a grounded
  pin6 would hold the low side permanently off.
- Regressions introduced by the rework: Q8 left orphaned on sch+PCB (gate NC, D/S dangling);
  U1 symbol Footprint field empty; C32 deleted so the commutation loop has no local bypass
  (nearest input cap now 13.97mm, return leg 18.43mm); D8 (SS56) deleted and D13 (E1J, Vf 1.7V)
  put in the freewheel slot where it can never conduct against a 0.9V body diode.
- NTTFS5C680NL is 60V / 20A / 26.5mOhm - better thermals than the DMT6030 but the same 60V, so
  the SMBJ54A (87V clamp) mismatch is unchanged. onsemi.com's TLS cert is expired and blocks
  both curl and WebFetch; distributor parametrics were the workaround.
- Setting a value string to "DNP" is not the same as KiCad's (dnp yes) attribute - R33 still
  exports into BOM/position files, now with "DNP" in the value column.

## Netlist extractor correctness (2026-08-12, second pass)

The geometry-derived netlist had two bugs that produced confident wrong answers, not
crashes. Both were found only by cross-checking against the PCB's own pad net names
(`buck-converter-real.kicad_pcb`) and comparing partitions, not net names.

- **Symbol transform order.** KiCad applies the symbol ROTATION first and the MIRROR
  second. Doing it the other way round gives identical results for symbols that have
  only a rotation or only a mirror - which is most of a board - and silently SWAPS
  pin 1 with pin 2 for symbols that have both. On a 2-pin polarised part that inverts
  the diode. This produced a fake "SS56 shorting the level shifter" finding that made
  it all the way into a report.
- **DeMorgan / alternate body styles.** Sub-symbols are named `<lib>_<unit>_<style>`.
  Filtering only on unit and not on style emits BOTH pin sets, at different
  coordinates, inventing phantom pins. Symptom was GND and +3.3V fragmenting into
  singletons while ordinary two-pin nets looked fine.
- Cross-check procedure that caught both: build {(ref,pin) -> net} from the .kicad_sch
  and from the .kicad_pcb, then verify the two PARTITIONS agree (net names differ
  between the files, so names cannot be compared directly). Disagreement count went
  53 -> 45 -> 5 as each bug was fixed. The residual 5 were genuine PCB staleness.
- Corollary worth keeping: the PCB is a free, independent netlist oracle for any
  schematic-parsing work, but it is only valid where the board is in sync. Detect
  staleness by looking for refs/pins present in one file and not the other, and for
  Value mismatches (here: Q2 still `SUD08P06-155L` on the board, D1 absent entirely).

## Full board review (2026-08-20, HEAD 00e6347)

Report: BOARD-REVIEW.md. 17 findings, 2 blockers.

- **Wrong finding (B2): the schematics are not disconnected roots.** No .kicad_sch holds a
  `(sheet ...)` node because the project uses KiCad 10 top-level sheets:
  `schematic.top_level_sheets` in the .kicad_pro lists each file (main and buck since
  8f6bab5, before this review; USB since d029bcc). Global labels join them, and a netlist
  exported from `Forest-Sensor-Platform.kicad_sch` covers all of them. The PCB's
  `/Forest-Sensor-Platform/...` and `/Buck Converter/...` net prefixes are the top-level
  sheet names, not traces of a lost parent sheet. Read `top_level_sheets` before calling
  separate roots disconnected.
- Refs partition cleanly 70 + 32 = 102 with no collisions and nothing missing. Worth
  checking before proposing a re-annotate.
- **ERC/DRC "clean" was an artifact of the ignore lists.** ERC had `power_pin_not_driven`,
  `isolated_pin_label`, `single_global_label`, `four_way_junction` ignored -> 0 violations became
  21. DRC had 6 checks ignored -> 31 became 257. Method: copy the project to scratch, walk
  `erc.rule_severities` / `board.design_settings.rule_severities` in the .kicad_pro rewriting
  every `ignore` to `warning`, re-run. Never trust a 0-violation ERC without reading the
  "Ignored checks" block the report prints at the end.
- **Q2 pinout finally confirmed from the manufacturer, not inferred.** pdftotext drops the
  "Internal Structure and Marking Code" graphic entirely, so render it: `pdftoppm -png -r 150
  -f 1 -l 1` then read the image. Shows 1/2/3 = S, 4 = G, 5-8 = D. mccsemi.com 403s WebFetch
  but serves fine to curl with a browser User-Agent.
  The footprint was independently verified correct against the datasheet's own suggested solder
  pad layout (4.42 x 3.81 tab, 0.61 x 1.27 pads, 1.27 pitch). Symbol wrong, footprint right.
  New clue for spotting cloned-symbol errors: the symbol's Description field still reads
  "-8.4A Id, -60V Vds ... TO-252-2", i.e. the SUD08P06 it was cloned from, while the real part
  is -25 A / -100 V / DFN5060. Check Description against MPN when auditing a custom symbol.
- **KiCad 10 .kicad_pcb syntax changed under the old parsers.** `(segment ...)` and `(via ...)`
  are multi-line, and pads/tracks now carry `(net "NAME")` as a STRING, not the old
  `(net <id>)` index into a net table. Regexes written for v7/v8 silently match zero items and
  produce empty analyses that look like "no power nets found" rather than erroring.
- Corollary trap hit twice: grabbing a fixed-size window (`s[start:start+3000]`) around a
  footprint to read its attributes. R33's block is ~1400 lines, so the window missed
  `(attr smd dnp)` and reported the DNP as absent - a false positive on an already-fixed bug.
  Map footprint start lines and slice between consecutive starts instead.
- **The pack is 3S, not 4S.** The 2026-08-08 note says "4-cell NiMH (~4.8-6.0V)"; both
  BUCK-TOPOLOGY-REPORT.md and Q2-PMOS-BUCK-SIM.md say 3S, and the /2 VSENSE_OUT divider agrees.
  This matters: at 4S the ~6.0-6.4 V rail would sit at the 6 V abs max of U13 (TPS22991) and
  U8 (LM66200); at 3S (3.6-4.8 V) there is real margin and there is no abs-max finding. Older
  notes are not evidence - re-derive supply rails from the divider ratios before claiming an
  overvoltage.
- Analysis I nearly reported and had to walk back: with Q2's gate strapped to source, the
  drive appears to dump 12 V / 22 ohm = 545 mA through R56 into an 0603. It does not - the
  zener rail is fed only by R57 (10k) and held by C24 (1 uF), so the PNP pulling down just
  charges C24 and the rail collapses toward Solar In within a few cycles. Steady state is
  "no switching", not "R56 burns". When a fault node is backed only by a high-Z rail, compute
  what the rail can actually source before quoting an I = V/R fault current.
- LM66200 ST is open-drain and "must be pulled up" (TI SLVSG04 7.3.3). D2/D6 have the LED
  anode ON the ST pin with only a resistor to GND below - dark in both states. D12 on the same
  board is wired correctly (rail -> R -> LED -> GPIO), so compare indicator wiring across a
  board before assuming the designer misunderstood the part.
- STM32WLE5 pin functions are quick to verify against Zephyr's hal_stm32
  (https://github.com/zephyrproject-rtos/hal_stm32, `dts/st/wl/stm32wle5jbix-pinctrl.dtsi`).
  Confirmed PB15/PA15 = I2C2 (not I2C1 as the net names claim), plus every ADC/SPI/UART/TIM
  assignment.

## Full board review after the sheet split (2026-08-22, uncommitted tree on `split`)

Report: BOARD-REVIEW.md (rewritten). 18 findings, 2 blockers.

- **Unnamed QFN EP pads fail silently.** `buck-forest:CH572D` draws the exposed pad as four
  0.67mm sub-pads with pad name "" (cloned from an Analog Devices QFN template - the descr
  URL still says so). The symbol's GND is pin 21, so the EP maps to nothing: no net on the
  PCB, zones keep clearance from it, and NEITHER ERC NOR DRC flags it. On the CH572D the EP
  is the ONLY ground pin. Detection that worked: pad-level partition cross-check - 353/354
  pins matched and the single sch-only pin was U9.21. An unnamed pad is legal; a symbol pin
  with no pad to land on is only visible by diffing pin sets.
- **R41 1.5k from V5 to VDD3 looked like a misplaced USB pull-up but is a WCH datasheet
  requirement**: single-5V supply needs a "rated 1.5Kohm resistor in series between the V5
  and VDD33 pins" plus 2.2uF at V5 and 2.2u||0.1u at VDD33. Verify odd-looking parts against
  the DS before flagging. The caps, however, are BOTH on the V5 side - VDD33/VIO33 have zero
  capacitance, which is a real defect.
- **CH572 loads its 32MHz crystal internally** (RB_XT32M_C_LOAD, 6-20pF/pin, "usually 111b");
  the official EVT schematic has no external load caps. The board's 18pF C26/C27 would push
  CL from the crystal's 12pF spec toward ~19pF -> DNP them. WCH datasheet fetch workaround:
  wch-ic.com and lcsc.com block curl, but openwch/ch570 on GitHub carries CH572DS1_en.PDF
  and the EVT schematic (raw.githubusercontent.com works).
- **Power-domain audit caught the worst new bug**: CH572D is 5V-only powered and +5V is off
  by default (boost gated by 5V_EN, 1M pulldown), while +3.3V is always on. R29's 10k pull-up
  on WIO-RST lands on the unpowered CH's PA6, whose ESD diode can clamp the Wio's reset low
  -> node may never boot, and the CH gets phantom-powered through pad diodes (LEDs, UART,
  SWD paths too). Rule: for every net crossing a power-domain boundary, ask what happens
  when exactly one side is powered. Recommended fix is the DS single-3.3V config.
- Q2 gate blocker finally closed and confirmed at all three levels: symbol pins (G=4),
  footprint pads (independent of symbol), and PCB routing (pad 4 = Net-(Q2-G)).
- CH572 facts worth keeping: CFG_RESET_EN defaults 0 (PA8 reset alt-function off, safe as
  UART); bootloader enabled by default, entry strap per EVT = 5.1k from VDD33 to PA1(=D+)
  at power-on (board has no strap -> unrecoverable after first flash); ANT pin is "connect
  directly to the antenna" - no matching network needed.
- kicad-cli 10.0.4 `sch erc` on a .kicad_sch with no matching .kicad_pro (usb.kicad_sch or
  buck_converter.kicad_sch alone) uses default severities and reports power_pin_not_driven
  as ERRORS. Run ERC on `Forest-Sensor-Platform.kicad_sch`, which covers every top-level
  sheet with the project's severities.

## Respin check (2026-11-30, b2398bb)

Report: RESPIN.md.

- Whole-board netlist: `kicad-cli sch export netlist --format kicadxml
  Forest-Sensor-Platform.kicad_sch` gives all 116 parts with their top-level sheet paths.
  pcbnew's Python module (system python3) loads the board, so a pad-by-pad cross-check
  against that export takes a few lines; every pin matched except U11's two NC pins, which
  the board grounds.
- `kicad-cli pcb drc --schematic-parity` (10.0.8) reads only the first top-level sheet:
  it reports the other sheets' 46 parts as extra footprints, plus 54 net conflicts. Not
  real; use the cross-check above.
- Bench results for V1 live in the firmware repos' notes (links in RESPIN.md), not in
  BOARD-REVIEW.md. Read them before reviewing this board again.
