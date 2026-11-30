# Sourcing and BOM

## Digi-Key sourcing fields into the schematic (2026-08-18)

- `Forest-2.xlsx` is a Digi-Key "My Lists" export, not an order: it carries 34 line items
  spanning BOTH boards, and several have a blank Requested Quantity (listed, never
  quoted - e.g. OSTVN06A150 for J7, so no unit price came across). Parse it with raw
  zipfile + ElementTree; openpyxl is not in the pixi env.
- Only 11 of the 34 line items map onto `Forest-Sensor-Platform.kicad_sch`; the rest are
  buck/MPPT parts. Match on footprint geometry, not just description - the two GCT
  tactile switches and the 0-ohm jumper both fail on package even though the function is
  right.
- Sourcing lives in three hidden symbol properties (`MPN`, `Manufacturer`, `Digi-Key PN`)
  plus `Datasheet`. `bom_settings.fields_ordered` in the .kicad_pro must list a field for
  it to reach the CSV; `bom_presets` stays empty, so `kicad-cli sch export bom` ignores
  the project settings entirely and needs the whole column set passed via
  `--fields`/`--labels`/`--group-by` (the exact invocation is in BOM.md).
- kicad-cli here is 10.0.4 now and DOES load the v10 (20260306) schematic - the older
  note about 9.0.8 being unable to is stale.
- Same Sky UJ20-C-H-G-SMT-2A-P16-TR is a dimension-for-dimension drop-in for KiCad's
  `USB_C_Receptacle_GCT_USB4105-xx-A_16P_TopMnt_Horizontal` (shield holes 8.64, pads
  6.40/4.80/3.50, bosses 5.78 x phi0.65, row 3.68 from edge). GCT's SWT0210 spec sheet
  has no land-pattern page at all, so that footprint cannot be confirmed from the
  datasheet alone.
- Editing .kicad_sch/.kicad_pro on disk while KiCad holds the project open (.lck files
  present) means a GUI save silently reverts the edit. Back up first, then reload the
  project in KiCad before touching it again.

## Duplicate manufacturer field (2026-08-19)

- Symptom reported as "the field values were removed". They were not: all 13 MPN /
  Digi-Key PN sets were still in the .kicad_sch and .kicad_pcb. What actually happened is
  the project's bom_settings already listed a legacy all-caps `MANUFACTURER` field, and
  opening the Symbol Fields Table materialized it - EMPTY - onto all 70 symbols, next to
  the lowercase `Manufacturer` field carrying the real data. Two manufacturer columns,
  one of them blank, reads as data loss.
- Lesson: before inventing a BOM field name, check `schematic.bom_settings.fields_ordered`
  in the .kicad_pro for a field that already means the same thing. KiCad will happily
  carry both.
- Fixed by folding the values into `MANUFACTURER` and deleting the lowercase duplicate in
  both .kicad_sch and .kicad_pcb; bom_settings now shows `MANUFACTURER` under the label
  "Manufacturer". `PARTREV`, `STANDARD` and `MAXIMUM_PACKAGE_HEIGHT` are the same kind of
  legacy artifact - present on all 70 symbols, empty everywhere, hidden from the BOM.

## Sourcing the rest of the board (2026-08-19)

- `SOURCING.md` holds Digi-Key category + parametric filters + keyword string for the 57
  components with no MPN, collapsed into 19 line items. Ratings were picked from the
  netlist (which rail each part actually sits on), not from the schematic value string.
- Four line items cannot be ordered as drawn: C9/C13 are 10uF 50V in 0603 (0603 tops out
  at 25V for 10uF - no such part exists), C46 is 22uF 10V 0603 biased at 5V (keeps ~1/3
  of its value), R38-R40 have no value, and R21/R22/R31/R36/R37/R44 read `1m`.
- The `1m` bug is the important one: KiCad reads lowercase m as milli, so those six read
  1 milliohm. All six are enable-pin pull-downs (U2 ON, U8 ON, U4/U7 GPIO_EN, TPT482 RE
  and DE, 5V_EN) - at 1 milliohm they are shorts holding every one of those functions
  off. Intended value is 1M.
- Five nets dangle with one node each - BAT_ISENSE, VSENSE_OUT, VSENSE_VIN, PWM_Buck,
  /Batt_Out - all buck-board signals. The 6-position 103R/103P006BB100 micro BTB pair on
  the Digi-Key list is the obvious interconnect (5 signals + ground) but has no symbol
  placed yet.
- Separately, `Battery_Out` (C34 + U13.1) has no source at all, and `/Batt_Out` (U8.6)
  looks like it should be the same node under a different name.
- Useful workflow: `kicad-cli sch export netlist --format kicadsexpr` then walk the
  `(nets ...)` section. Getting per-pin nets from the .kicad_pcb does not work here - the
  board's pads still carry empty net names.

## BOM field fill-out (2026-08-20)

Report: PART-SELECTION.md. All 92 purchasable parts across both sheets now carry
MPN/MANUFACTURER/Digi-Key PN/Datasheet; only mounting holes and test points are blank.

- The digi-mouse-search MCP server (a local checkout) is not registered with this
  harness. Drove it over stdio JSON-RPC the same way as the ngspice server; helper in the
  session scratchpad (initialize -> notifications/initialized -> tools/call). Credentials
  are Client_ID / Client_Secret in its secrets.txt, mapped onto DIGIKEY_CLIENT_ID /
  DIGIKEY_CLIENT_SECRET. Mouser is unconfigured, so everything came from Digi-Key.
- Its `part_details` tool returns NOT FOUND for manufacturer part numbers that
  `search_parts` finds immediately (Digi-Key answers 404 on the details endpoint and the
  server correctly reports that as a negative lookup). Use `search_parts` with the exact
  MPN as the keyword instead.
- Digi-Key keyword search is fuzzy on values - "1uF 25V X7R 0603" returns mostly 0.1uF
  parts. Searching with Digi-Key's own description phrasing ("CAP CER 1UF 25V X7R 0603")
  matches far better, and searching a known MPN is exact.
- Results come back as whichever packaging variation the server picked, usually the reel;
  Digi-Key numbers cut-tape and reel variants of one MPN differently, so record the MPN as
  authoritative and treat the Digi-Key PN as a pointer.
- Editing .kicad_sch/.kicad_pcb: locate each top-level (symbol / (footprint block with a
  paren-depth walker that skips string literals, then regex-patch properties inside that
  slice only. Appending a new property node after the last existing one keeps every other
  byte identical, which a full parse-and-regenerate would not. kicad-cli is 10.0.4 now
  (was 9.0.8) and loads these v10 files fine, so BOM/pos export works from the CLI again.
- Three parts on Forest-2.xlsx do not fit what is drawn: SS56F is SMAF but D5/D8 use D_SMA;
  SWT0210-045026GSA does not land on the PTS647 footprint; INA180A1QDBVRQ1 is SOT-23-5 but
  U1 is SOT-23-6. Buying to the footprint (SK56A-LTP, PTS647SK38SMTR2 LFS, INA181A1IDBVR)
  avoids three layout changes. U1's REF pin is tied to GND, which is what makes the INA181
  behave as the INA180 the list intended.
- MLCC DC bias drove two choices: C46 went 10V -> 16V in the same 0603 case (keeps ~half
  instead of ~a third at 5V bias, no layout change), and C11/C20 at 1206/50V keep well
  under half at panel voltage - the fix if ripple measures badly is 1210, which does not
  fit 1206 pads.
- R33 had Value "DNP" but dnp=no and in_bom=yes, so it would have been stuffed alongside
  R34 and shorted +3.3V to +5V. PCB side needs (attr smd dnp), not a (dnp yes) node - the
  footprint format differs from the schematic's.

## Gap-fill order for the Digi-Key list (2026-08-23)

- `Forest-2-gapfill.csv` holds the 18 missing/short line items vs Forest-2.csv; upload to
  Digi-Key myLists and map the four columns. Wio-E5 / CH572D excluded on request; XT30PW-M
  (J6) is not stocked by Digi-Key at all - source the Amass connector elsewhere. 18pF
  crystal caps deliberately NOT ordered (C26/C27 are DNP per the 2026-08-22 review).
- digi-mouse-search MCP again driven over stdio (helper: scratchpad dms.py, the checkout's
  own venv python). search_parts arg is `keyword` (not query); results
  default to the REEL offer with 2k-5k MOQ even when a cut-tape offer exists.
- Cut-tape Digi-Key PNs can be derived safely from the reel PN because Forest-2.csv itself
  confirms the conventions: Stackpole `<MPN>TR-ND` -> `<MPN>CT-ND`, Samsung numeric
  `1276-xxxx-2-ND` (TR) -> `-1-ND` (CT). Derived this way: 1276-1860-1-ND and the five
  RMCF CT PNs; all others were returned as CT offers directly.
- Part swaps where the schematic MPN has no cut-tape offer: GMT31X7R106K50NT2 (AEC reel
  only) -> Knowles C1206X7R500-106KNE-CT; GRM31CR61A476ME15L (reel) -> ...ME15K (same cap,
  packaging-code suffix differs, CT MOQ 1). SK56A bought as SMC Diode Solutions SK56A
  (4786-SK56ACT-ND) instead of MCC SK56A-LTP whose only DK offer is a 5000-piece reel.

## Digi-Key cart check, Forest-2.csv (2026-10-07)

- The cart export has no Customer Reference or Reference Designator data (the gap-fill
  references did not come through), so the check has to go by MPN against a
  `kicad-cli sch export bom` of ALL THREE sheets. There is still no root sheet, so export
  them one at a time: main, buck_converter, usb. The USB sheet has no MPN fields, so match
  it by value.
- Rows 1-28 are the original list, rows 29-57 are a second full upload of the main sheet's
  BOM, and rows 58-76 are the gap-fill. Every main-sheet IC and connector that was on the
  first list therefore appears twice (2x U6, U10, U11, J1, J3, L5; 4x LM66200 and
  TPS22991).
- EMK316B7106KL-TD (16 V) had been put in for C11/C20, but those two caps sit on
  /Solar In (23.6 V Voc, with a TVS clamp far above that). The 50 V cut-tape part is the
  Venkel C1206X7R500-106KNE-CT, MOQ 10 strip. When a swap is made just to get MOQ 1,
  check the voltage rating against the net, not the value.
- ZXCT181A1W6-7 (Diodes) has the same SOT26 pins as INA181A1IDBVR (1 OUT, 2 GND, 3 IN+,
  4 IN-, 5 REF, 6 VS), the same gain (20 V/V), the same -0.3..26 V common-mode range
  and the same supply range. The electrical table is close to line for line, and VOS max
  is better (400 vs 500 uV). The Diodes land pattern is 0.95 pitch with a 2.40 mm
  pad-row spacing, so it fits the KiCad SOT-23-6 footprint.
- Fix-part sourcing (Forest-2-fixes.csv): every in-stock 10 uF 50 V X7R 1206 on Digi-Key
  is a Marketplace listing (Venkel, Cal-Chip). Samsung, TDK (C3216 and CGA5) and AVX are
  all at 0. C11/C20 take the Yageo CC1206KKX5R9BB106 (50 V X5R) instead. X5R is already
  used on that sheet (C22/C23, C24), and keeping 50 V matters more than X7R, because the
  P6SMBJ33A input TVS clamps at 53 V. RMCF0603FT1M00 is out of stock in every packaging;
  RMCF0603FG1M00 is the same Stackpole resistor on a different reel code.
- eparts-search MCP output has no Marketplace flag. It picks one packaging per product and
  breaks ties by list order, so it often reports a reel (MOQ 2000-10000) when cut tape is
  in stock. The raw Digi-Key responses, including `MarketPlace` and the stock and MOQ of
  every packaging, are in eparts-search's local cache database
  (cache.sqlite3 in its state directory; response_cache.payload, JSON). Read them from there: it costs no API budget. An MPN
  that several manufacturers share (P6SMBJ33A) comes back empty from part_details, so look
  it up by its Digi-Key PN instead.
