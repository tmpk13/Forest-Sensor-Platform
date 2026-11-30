# Forest Sensor Platform - changes for the next spin

Checked 2026-11-30 against the V1 design as built (schematic and board at b2398bb), the
bring-up notes from both V1 boards, and the CH572 datasheet (CH572DS1 V1.1). Bracketed
IDs such as [H1] point to [BOARD-REVIEW.md](BOARD-REVIEW.md), which has the original
analysis; this file has what to change and what the bench has shown since.

The bench notes live with the firmware:

- ch572-bridge-rs: [notes/board.md](https://github.com/tmpk13/ch572-bridge-rs/blob/main/notes/board.md),
  [notes/flashing.md](https://github.com/tmpk13/ch572-bridge-rs/blob/main/notes/flashing.md)
- long-range-radio-rs: [notes/board.md](https://github.com/tmpk13/long-range-radio-rs/blob/main/notes/board.md),
  [docs/v1-board-test.md](https://github.com/tmpk13/long-range-radio-rs/blob/main/docs/v1-board-test.md)

## First: run the tests V1 has not had

Nothing in these repos records sections 6 (power paths on battery) or 7 (charger) of the
V1 board test on either board. They cover what no one has yet seen work: booting on
battery with the CH572D unpowered [H3], the buck's gate drive, efficiency and
temperatures at 1 A, and the voltage ceiling. Anything they turn up belongs in this spin,
so run them before the layout is frozen.

## Must change

### 1. Y2: update from the library, reroute XI/XO [P3]

The board still has the mirrored footprint that shorts XI to XO; DRC reports Y2 as
different from the library copy, which b402d0c fixed. Both V1 boards needed the crystal
turned 90 degrees by hand.

### 2. Decouple VDD33 [H1]

U9's VDD33/VIO33 net (pins 6 and 7) holds only R41. Until 2.2 uF and 100 nF were added
there by hand (2026-11-17), both bridges restarted whenever USB traffic started; with
them the restarts stopped. Place 2.2 uF in parallel with 100 nF at pins 6/7, as the
datasheet asks.

### 3. Power the CH572D from +3.3V [H3]

U9 runs only from +5V: USB, or the boost under the Wio-E5's 5V_EN. On battery it is off
while R29 (WIO-RST's pull-up), R23/D10, R24/D11 and SWDIO feed its pins, so it sits half
powered through its protection diodes (up to about 0.6 mA). The 5 V scheme also let
VDD33 reach 4.5 V on board 1 (4.0 V absolute maximum) while the chip was not running,
and it rules out the chip's low-power modes: the datasheet allows no pause, sleep or
power-down on a 5 V supply (section 5.1) and gives 1.3 mA as the minimum current there
(table 19-3).

Change to the datasheet's single 3.3 V supply:

- VDD33 and VIO33 on +3.3V, V5 tied to VDD33.
- Delete R41. C28 and C29 move to VDD33 and become item 2's capacitors.
- VBUS through a divider (for example 100k over 200k) to PA10 or PA11, today's test pads
  TP7/TP9, unused by the bridge firmware, so the firmware can tell when USB is present.

The cost is firmware. The CH572D is then always powered, so the bridge must sleep while
VBUS is absent (with RB_PWR_LDO5V_EN = 0, the single-VDD33 setting) and wake on the VBUS
pin: awake it draws milliamps (idle alone is 1.7 mA), asleep about 1 uA. Without that
firmware the change swaps the 0.6 mA leak for a larger drain.

### 4. A boot button for the CH572D [M3]

Add a button from VDD33 through 5.1k to D+ (PA1), the Download button on WCH's
evaluation board. The bridge firmware's jump into the ROM bootloader reached it on
hardware, but its writes failed and the CH572D stayed off USB until a power cycle
(ch572-bridge-rs notes/flashing.md). The strap is the documented way back in; on V1 it
means tacking a 5.1k from R41's U9 end to D+.

With item 3 the CH572D no longer powers up when USB is plugged in, so the button acts at
the board's next power-up: hold it while connecting power (pack off, then USB-C).
Untested: holding it through a software reset, since the ROM checks PA1 when it starts.

### 5. D7 and the sensor-supply strap [P1, P2]

Together these caused the 200 mA fault at board 1's first power-up, and the layout has
both unchanged. D7's pin 1, where `Diode_SMD:D_SMA` draws the cathode mark, is on GND;
R33 and R34 are two ordinary 0805 footprints, so a hand build fits both and ties +5V to
+3.3V.

- Swap D7's pins so the mark sits on the sensor-supply side.
- Replace R33/R34 with a 3-pad solder jumper (center to the sensor supply, outer pads to
  +3.3V and +5V), labeled on the silkscreen.

### 6. A hardware cutoff for Battery_Out overvoltage [H4]

If the pack comes off or F1 trips while the panel delivers, Battery_Out rises toward the
panel voltage faster than the firmware can react (rule 2 of the board test), and U8, U10
and U13 are 6 V parts. The SMAJ5.0A that H4 suggests does not solve this: it starts
conducting at 6.4-7.0 V, above those maximums, and a TVS takes pulses, not a converter's
continuous output.

Force the switch off in hardware instead:

- Detect Battery_Out above about 5.0 V (the firmware stops charging at 4.2 V): a
  comparator with a reference and an open-drain output, on a divider (sharp threshold),
  or a 4.7 V zener into an NPN base (about 5.3 V, soft knee).
- Let it pull Q3's gate low, with 1k between PB10 and Q3's gate so the pull-down wins
  against the pin.

Without a pack the output then stays near the trip point instead of running away. It
also limits the damage in rule 4's case: a Wio-E5 halted in a debugger while TIM2 keeps
switching.

## Should change

- **C26/C27 [H2]:** still 18 pF and not marked DNP, though both V1 boards had them
  removed; the CH572 loads Y2 internally. Delete them or mark them DNP.
- **D2/D6 [H5]:** the anode sits on the LM66200's open-drain ST pin, so they never
  light. Rewire as rail, resistor, LED, ST (like D12), or delete them with R13/R16.
- **D4 [M1]:** the P6SMBJ43A clamps at up to 69.4 V, above D5/D8 (60 V) and
  C11/C20/C24 (50 V). An SMBJ30A (30 V standoff, 48.4 V clamp) protects them and clears
  the panel's 23.6 V open-circuit voltage with room for cold weather.
- **U7 [M5]:** can put the boost onto VBUS of a port strapped as a sink, and the bridge
  firmware never enables it. Delete U7 and R22 unless the board should power USB
  devices; without it, item 3's VBUS sense cannot be fooled by the board's own boost.
- **R35 [M6]:** value 100 ohm, part number 0 ohm. Make it 0 ohm: at 100 ohm the soil
  probe's supply drops 1 V per 10 mA.
- **RS-485 [M4]:** a TVS on the bus lines at J7 (an SM712-class part fits RS-485's -7
  to +12 V range), and a pull-up on U6's R output (PB7, `UART-1-RX`), which floats during
  every request; the firmware works around it with PB7's internal pull-up. Termination
  and fail-safe bias are not needed for the soil probe (long-range-radio-rs
  notes/board.md).
- **R1 [M2]:** on each force terminal only one of the two pads has copper (DRC reports
  two unconnected items), so the shunt's own metal completes Battery_Out and the fuse
  side. Join each pad pair with copper.
- **USB sheet part numbers [M7]:** U9, Y2, J9, C26-C29, D10, D11, R23, R24 and R41 have
  no MPN, so the BOM export leaves them out.
- **U9 assembly:** both boards needed U9 reworked (board 1 tilted on too much
  exposed-pad solder, board 2 had dry side pads). Lengthen the side pads outward for an
  iron, or have the fab place U9.
- **Current at rest:** D3 and R19 draw 2-3 mA whenever Battery_Out is up [L2], more than
  anything else at rest; delete them or raise R19 to about 10k. The R12/R14 divider draws
  0.2 mA; 100k/100k cuts that to 20 uA, and the 1k/100 nF filter at the ADC pin still
  feeds the sampler. U6's receiver adds 1 mA unless the firmware turns it off (PB9 high)
  between polls.

## Rules and hygiene [L1, M8]

With every DRC check enabled the V1 board shows 284 violations, nearly all of these:

- Footprint-inherent errors that bury real ones: U6's MSOP-10 pad gaps (8 clearance
  errors, 0.15 mm against the 0.2 mm rule), J1's pads 0.194 mm from its NPTH pegs, and
  SMA1's edge-launch pads at the board edge. Exclude them, or give U6 a 0.15 mm rule.
- Ten GND pads reach the pour through one spoke: U13.4, J1's four GND pads, U8.5, U2.5,
  Y2.2, U1.2 and U1.5. Add spokes or connect them solid.
- No courtyard on U3 (the largest part) or the test pads.
- J6, J7 and J14 differ from their library copies (the stock footprints changed since);
  update them along with Y2.
- One net class (Default, 0.2 mm) and zero minimum track width and clearance, so DRC
  cannot flag a thin power trace. Add a power class for Solar In, the switch node,
  Battery_Out and VUSB.
- 121 silkscreen texts are below the 0.8 mm minimum height.

## Names and leftovers [L2]

- U6's enable nets are misnamed: `Receiver_Input_Enable` is /RE and
  `Receiver_Output_Enable` is DE. `/I2C-1-*` lands on the Wio-E5's I2C2. The wiring is
  right.
- The main sheet's title block reads "MPPT Buck NiMH charging", the buck sheet's title.
- J4 feeds U10 backwards when 3.3 V is applied there (output above input, outside TI's
  absolute maximum); mark it bench-only on the silkscreen.
- `board.kicad_sch` (an empty root no sheet uses) and `CH572D.pretty` (the abandoned
  CH572D module footprint) can go.

## Already done on V1

- **B1:** U9's exposed pad is pad 21 on GND, with five vias in it.
- **P4:** the 0.4 mm exposed-pad paste squares are on the board.
- **B2 was not a fault.** The project uses KiCad 10 top-level sheets: the .kicad_pro
  lists all three schematics. The netlist exported from `Forest-Sensor-Platform.kicad_sch`
  holds all 116 parts, and every pin's net matches the board except U11's two NC pins,
  which the board grounds. The 46 extra footprints that the command-line parity check
  reports are an artifact ([notes/reviews.md](notes/reviews.md)).
