# MCU and interfaces

## CH32V203K8T6 integration (2026-07-03)

- Symbol + footprint pulled from LCSC (C5372188) with `uvx easyeda2kicad --full --lcsc_id=...`
  into project libs `forest-ch.kicad_sym` / `forest-ch.pretty` / `forest-ch.3dshapes`.
  Registered at project scope in `sym-lib-table` / `fp-lib-table` with `${KIPRJMOD}` URIs;
  3D model paths in the .kicad_mod files rewritten from absolute to `${KIPRJMOD}`.
- Crystal SD2008M00020001 (C7294735, 8MHz HC-49S-SMD) converted the same way.
- kicad-cli on this machine is 9.0.8 and cannot load/render this v10 (20260306) schematic,
  so schematic exports must be done from the KiCad 10 GUI.
- Crystal is specified for CL=20pF but the LCSC order only has 15pF C0G caps.
  Two 15pF gives effective CL ~= 12.5pF (with ~5pF stray) -> oscillator runs a few tens of
  ppm fast. Fine for MCU clock/USB via PLL; order ~30pF caps if timing accuracy matters.
- BOOT0 is PB8 (pin 31): 10k pulldown (R21) for normal flash boot. NRST has an internal
  pullup; R22/C32 (10k + 100nF) added as belt-and-braces reset network.
- MCU block parked off-sheet at x=-70..0, y=150-240 (same scratch area as the buck FET
  cluster) since the B-size sheet is full; unwired, to be placed and wired in the GUI.

## Net audit of the debug/comms interfaces (2026-08-19)

Checked by two independent paths that agree: a geometric trace of
`Forest-Sensor-Platform.kicad_sch` (symbol placement + wires + junctions + label merge)
and the pad-level net names already baked into `Forest-Sensor-Platform.kicad_pcb`.
`kicad-cli sch erc` reports 0 violations and cannot catch any of this - every finding
below is a pin-role/semantic error, which ERC has no model for.

```mermaid
graph LR
  USB[USB-C J1] -->|D+/D-| U4[U4 CH572D module]
  U4 -->|SWDIO/SWCLK/RST| U3[U3 Wio-E5 STM32WLE5]
  J2[J2 JST-SH 5p] -->|SWDIO/SWCLK/RST| U3
  U4 -->|USART2 PA2/PA3| U3
  U3 -->|USART1 PB6/PB7 + PA9/PB9| U6[U6 TPT482 RS-485]
  U6 -->|A-Y / B-Z linked 0R| J7[J7 6p terminal]
```

- SWD is correct. Wio-E5 pin 3 = PA13 = SWDIO and pin 4 = PA14 = SWCLK per the module
  datasheet (Table 1), and both the symbol and the nets follow that. The symbol's pin 28
  as NC is also right - the datasheet calls PB0 there "Unavailable, suspended treatment".
- The Wio<->CH572D debug UART is correct including the crossover: PA2 (USART2_TX) lands on
  the module's UART_RX and PA3 (USART2_RX) on its UART_TX.
- **U6 TPT482-VS2R has the driver input and the receiver enable swapped.** Datasheet pinout
  is 1=R, 2=/RE, 3=DE, 4=D. As wired, PB6 (the actual USART1_TX pin, net `UART-1-TX`) drives
  pin 2 = /RE, and pin 4 = D (the transmit data input) is driven by PA9 through a net named
  `Receiver_Input_Enable`. Transmit data therefore toggles the receiver on and off instead of
  reaching the bus. Fix is to swap the two nets: PB6 -> pin 4, PA9 -> pin 2.
  The swap also fixes the idle states for free - R36 becomes a pulldown on /RE (receiver
  enabled by default, active low) and R37 stays a pulldown on DE (driver off at reset), which
  is exactly the right power-up state for a half-duplex node. Today /RE has no pull at all
  (floating CMOS input at power-up) and D is pulled low (bus break/space if the driver ever
  enables while PB6 is Hi-Z).
- Root cause worth remembering: 3PEAK names pin 2 "Receiver Output Enable" and pin 3
  "Driver Output Enable" in the pin table. The net names in the schematic
  (`Receiver_Output_Enable` on DE, `Receiver_Input_Enable` on D) are those two phrases
  shuffled, so the error came from matching datasheet prose to pins rather than pin numbers.
- R42/R43 = 0R deliberately strap the full-duplex TPT482 into 2-wire half duplex (A-Y and
  B-Z). That means J7.3/J7.6 are one bus line and J7.4/J7.5 the other. No 120R termination
  and no idle bias anywhere on the board - fine if the intent is to add them at the terminal
  block, but nothing on the schematic says so.
- `+5V` (LM66200 U2 mux output, feeding only U4 pin 9) has zero bypass capacitance. C46/C30
  sit on the boost side of the mux and C31 on the VUSB side, so the mux output is bare.
- U4 has no Value, MPN or Datasheet field, so it produces no usable BOM line and its IO
  voltage cannot be confirmed - it must be 3.3V to sit directly on PA13/PA14.
- Four local labels reach exactly one pin each: `BAT_ISENSE` (R38), `Batt_Out` (U8 VIN2),
  `VSENSE_VIN` (R40), `VSENSE_VOUT` (R39). These are the interface to the buck half, which on
  the shared PCB carries a `/Buck Converter/` prefix, so same-named nets stay disconnected.
  `PWM_Buck` crosses only because it is a global label; the other four need the same
  treatment. Note the ERC preset has "Label connected to only one pin" in its ignore list,
  which is why nothing flags them.
