# History

## Revision 0.0.5

* First hardware build

## Revision 0.0.6

* Fix: Added capacitors at output from inverting charge pump to stabilize operation
* Mod: Changed zero adjust from center voltage control to inverting input offset to allow wider adjustment range (untested)
* Mod: Changed feedback resistor 1k3 to 1k to allow lower gains (useful for CVBS capture)
* Mod: Changed selectable impedances to 75, 50, 37.5 and 30 Ohms (useful for CVBS capture)
* Mod: Increased coupling capacitor values to 100µF and 470nF (useful for CVBS capture)
* Mod: Remove copper around screw holes to avoid possible ground connection when soldermask gets scratched
* New: Added selectable crystal oscillator as clock source
* New: Added input protection with transistor zener clamp (untested)


## V1.5


Official production release version 1.0 effectively 30-50 units in the wild.

- BNC changed too much cheaper and case practical DOSIN
- Adaptor PCB developed for using the tang nank 20k and hsdaoh workflow
- 3D printable case designs
- Updated Bill of Materials


## V1.5a 

- Silkscreen cleanups 
- SMA changed to a more generic format (supporting all cables)
- Crystal package updated to a larger format, with higher load for PCM1802 boards support
- Updated Bill of Materials

## V2.5 (dev baseline)

- 4-layer 150 × 90 mm board (`hardware/kicad/dev/`) for Tang Nano 20K + dual `AD9235BRUZ-40` + dual `PCM1802DBR`
- On-board `LT3042` ultra-low-noise LDO (`VDDA = 3.0 V`), `LM2662` charge pump, `Q1`/`Q2` capacitance multipliers
- Dual 7th-order elliptic anti-aliasing filters, auto-resetting clipping LEDs, `LMK1C1106PWR` 1:6 clock buffer

## V2.6 (`hardware/kicad/v2.6-archive/`)

- Fix: Tied `U6` (`LM2662MX/NOPB`) pin 1 (`FC`) to `+5V` (pin 8) to move charge-pump oscillator from 20 kHz (audible band) to 150 kHz (~75 kHz switching)
- Perf: Upgraded internal filter clamp diodes `D103–D106`, `D203–D206` from `BAT54H` (~7.6–10 pF) to pin-compatible `BAS70WS` (`LCSC C77312`, ≤ 2.0 pF)
- Perf: Upgraded 3.3 V digital buffers `U2–U5` from `74VHC541D,118` to pin-compatible `74LVC541AD,112` (`LCSC C548806`)
- Fix: Unified all 75 `power:GNDA` instances to `power:GND` (`ERC multiple_net_names = 0`, `DRC net_conflict = 0`)
- Fix: Excluded DNP/graphic items (`H1–H9`, `Y2`, `Y3`, `C105–C107`, `C205–C207`, `C303–C304`, `C403–C404`, `J101/2–3`, `J201/2–3`) from BOM; corrected `L101–L206` value typos (`620nF/560nF` → `620nH/560nH`); added `C106/107/206/207` 0603 C0G metadata (`CC0603CRNPO9BN1R0`, `C277513`)
- Fix: Removed 18 zero-length dangling arc artifacts, redundant `0.0402 mm` + `0.0762 mm` `+5Vpcm` stubs (`track_dangling: 19 → 0`), and unpopulated `Y2` DNP silkscreen (`silk_overlap: 3 → 0`, `silk_over_copper: 5 → 1`); refilled all 4 GND planes
- Exports: Added JLCPCB Gerbers/drills/CPL, full & PCBA/DigiKey split BOMs, and schematic/assembly/copper PDFs under `hardware/gerber/v2.6/`, `hardware/bill_of_materials/v2.6/`, and `hardware/PDF/v2.6/`

