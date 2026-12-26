# MISRC V2.6 — Multi-Format Analog Video Archive Revision

Standalone KiCad 10 project derived from `hardware/kicad/dev` (`56eec9b`, V2.5), cleaned up and optimized for low-noise multi-format analog RF capture (VHS, S-VHS, Betamax, U-Matic, Betacam/SP, and LaserDisc in PAL/NTSC/NTSC-J) and **JLCPCB 4-layer PCBA + DigiKey split assembly**.

> Upstream V2.5 (`hardware/kicad/dev/`) is left intact on this branch for side-by-side comparison and case-panel compatibility (`hardware-extra/misrc_v2.5_case_panels`).

## Release Artifacts
- **KiCad project:** `hardware/kicad/v2.6-archive/` (`misrc_v2.6.{kicad_pro,kicad_sch,kicad_pcb}`)
- **Gerbers, drills & CPL:** `hardware/gerber/v2.6/` (mirrored in `fab/`) — upload `misrc_v2.6_gerber.zip` directly to JLCPCB
- **Bill of Materials (splits):** `hardware/bill_of_materials/v2.6/` (mirrored in `fab/`)
  - `misrc_v2.6_bom_full.csv` — all **302** populated parts (62 lines, 0 missing LCSC IDs)
  - `misrc_v2.6_bom_jlcpcb_pcba.csv` — **294** parts for JLCPCB PCBA (60 lines, 0 empty LCSC IDs)
  - `misrc_v2.6_bom_digikey_manual.csv` — **8** split/hand-solder parts (`2× AD9235BRUZ-40`, `6× C1812C944J5JLC7805`)
- **PDF exports:** `hardware/PDF/v2.6/`
  - `misrc_v2.6_schematic.pdf`
  - `misrc_v2.6_pcb_assembly.pdf`
  - `misrc_v2.6_pcb_copper_layers.pdf` (4 copper layers, 1 page per layer)
- **Verification reports:** `fab/drc_report.json` and `fab/erc_report.json`

## Board Size, Stackup, GND Planes & Impedance
- **Dimensions:** **150.00 × 90.00 mm** (13,500 mm²), **4 layers**, **1.60 mm** thickness.
  - Why not 100 × 100 mm? On `B.Cu` alone, footprint bounding boxes sum to **3,997 mm²** (`J301` 4× RCA = 986 mm², `J1`/`J2` = 51.9 mm each, `7× OS-CON` = 1,037 mm², `2× BNC` = 244 mm²); `F.Cu` sums to **3,611 mm²**. Shrinking to 100 × 100 mm would compromise analog/audio/digital isolation, require a full re-layout of all 328 footprints/4,496 routing items, and break `misrc_v2.5_case_panels` compatibility.
- **Recommended JLCPCB stackup:** 4-layer, **1.6 mm**, **1 oz (35 µm)**, **ENIG**, ~0.1 mm prepreg (e.g. **`JLC04161H-3313`**, matching `0.1 / 1.24 / 0.1 mm` FR4, εᵣ ≈ 4.5).
- **Refilled GND planes (unified `GND` net across all 4 layers):**
  - `In2.Cu`: **11,147.7 mm²** (~83%)
  - `In1.Cu`: **10,451.3 mm²** (~77%)
  - `B.Cu`: **10,071.3 mm²** (~75%)
  - `F.Cu`: **7,560.8 mm²** (~56%)
  - **GND stitching vias:** **1,553 / 1,628 (95.4%)**
- **Microstrip impedance check (`F.Cu` over `In1.Cu`, h = 0.1 mm, t = 0.035 mm, εᵣ = 4.5):**
  - `w = 0.160 mm` → Z₀ ≈ 49.8 Ω (ε_eff = 3.40)
  - `w = 0.338 mm` (clocks `/clk_in`, `CLK`, `SCKI1/2`) → Z₀ ≈ 32.2 Ω (λ/10 @ 40 MHz ≈ 395 mm, @ 200 MHz ≈ 79 mm)
  - `w = 0.500 mm` (RF input lines) → Z₀ ≈ 24.5 Ω (λ/10 @ 15 MHz ≈ 1,037 mm)
  - Existing symmetric RF and clock routing was preserved intact (< 0.03 λ at 15 MHz).

## Summary of V2.6 Changes
1. **BOM / DNP / Metadata cleanup:**
   - Excluded non-parts & DNP alternatives (`H1–H9`, `Y2`, `Y3`, `C105–C107`, `C205–C207`, `C303–C304`, `C403–C404`, `J101/2–3`, `J201/2–3`) via `in_bom=no` / `exclude_from_bom` (and `exclude_from_pos_files` on `H`/`Y`).
   - Fixed value typos on `L101–L106`, `L201–L206`: **`620nF` / `560nF` → `620nH` / `560nH`**.
   - Added missing 0603 1 pF C0G/NP0 metadata on DNP tuning caps `C106, C107, C206, C207` (`CC0603CRNPO9BN1R0`, `LCSC C277513`).
   - Verified `R109/R110/R209/R210` (`ARG06BTC4990`) and `R114/R115/R214/R215` (`RT1206BRD076K65L`) are both **1206** — no package mismatch.
2. **Power / Low-noise fix (`U6` `LM2662MX/NOPB`):**
   - Tied **Pin 1 (`FC`) to `+5V` (Pin 8)** in schematic and PCB (`0.25 mm` `F.Cu` trace under `U6`, min. via clearance `0.349 mm`). Moves the charge-pump oscillator from **20 kHz (~10 kHz switching, audible band)** to **150 kHz (~75 kHz switching, above audio band)** and increases `L2` (100 µH) ripple attenuation.
3. **Pin-compatible part upgrades:**
   - **`D103–D106`, `D203–D206`** (inside 7th-order LC filter): `BAT54H` (~7.6–10 pF) → **`BAS70WS` (`LCSC C77312`, ≤ 2.0 pF, 70 V, 70 mA, SOD-323)** for lower nonlinear capacitance. (`D101/D102/D201/D202` at the BNC input stay `BAT54H` for lower Vf and higher surge current.)
   - **`U2–U5`** (3.3 V digital buffers): `74VHC541D,118` → **`74LVC541AD,112` (`LCSC C548806`, SOIC-20W, tpd max 5.1–6.5 ns, ±24 mA, 5.5 V-tolerant inputs)**. *(Note: JLCPCB reel variant is `74LVC541AD,118`.)*
4. **ERC / DRC / GND cleanup:**
   - Unified all **75** `power:GNDA` instances (`power_supply`, `input_adc`, `input_adc_CH1`) to `power:GND` → `ERC multiple_net_names = 0`, `DRC net_conflict = 0`.
   - Removed **18** zero-length dangling arc artifacts plus the redundant `0.0402 mm` + `0.0762 mm` `+5Vpcm` round-tracks stubs → **`track_dangling: 19 → 0`**.
   - Removed `F.SilkS` from unpopulated DNP footprint `Y2` → **`silk_overlap: 3 → 0`**, **`silk_over_copper: 5 → 1`** (remaining line is `Y1` pin-1 corner over unpopulated `Y3` DNP pad).

## Verification Status
- **DRC (`kicad-cli pcb drc --schematic-parity`):** `0` unconnected items, `0` active errors (`9` intentionally excluded `courtyards_overlap` on co-located alternative footprints), `0` dangling tracks, `0` silk overlaps, `0` real parity errors (`26` pre-existing `footprint_filters_mismatch` on `H`/`J` symbols).
- **Pre-order checks:** Verify stock for `Y1` (`C6239321`), the 12× `LQW2UA*` inductors, and `74LVC541AD,118` reel vs `,112` tube on JLCPCB/LCSC; **inspect every CPL rotation in JLCPCB's 3D placement preview** (`FT Rotation Offset` applied to `AD8138ARZ`, DIP switches, and `DOSIN-801-0050`).

## Commissioning & Operations Notes
- **Channel mapping (sheet names are swapped upstream):**
  - `J101` / `U102` (`1xx`, sheet `Input_ADC_CH2` / `input_adc.kicad_sch`) = **Channel A (`-a`, `/DA0..11`)**
  - `J201` / `U202` (`2xx`, sheet `Input_ADC_CH1` / `input_adc_CH1.kicad_sch`) = **Channel B (`-b`, `/DB0..11`)**
- **Measured rail expectation:** After `Q1`/`Q2` capacitance multipliers, expect `+5VA` ≈ +4.3…+4.6 V, `-5VA` ≈ −4.0…−4.5 V, and **`VDDA` = 3.00 V** (`LT3042`).
- **Audio sample rate & headroom:** `misrc_capture` records 4× 24-bit @ **78,125 Hz** (`40 MHz / 512`, clock-locked to the ADC — resample offline to 48 kHz if needed). At `J301`, 0 dBFS ≈ **+7.4 dBu** (`1.82 Vrms`); use external **−14 to −16 dB XLR→RCA pads** with +4 dBu broadcast decks.
- **AUX (`J5`) warning:** `/AUX1` and `/AUX2` connect directly to `U4` (`74LVC541`, max 5.5 V, no negative voltage). Always scope deck head-switch test points before connecting.
- **Anti-aliasing filter:** With `BAS70WS`, simulated 50-Ω-terminated response is `−0.21 dB @ 5 MHz`, `−0.59 dB @ 15 MHz`, **`−30.53 dB @ 20 MHz`**, `−72.96 dB @ 25 MHz`. Because no ~100 Ω differential shunt resistor is fitted ahead of `AD9235`, simulation predicts ~+4 dB peaking around 17 MHz — verify with a sine sweep on first bring-up.
- **Guardrails preserved:** All C0G/NP0/U2J dielectrics, all 0.1% resistors, RF/differential traces, clock routing, and pinout of `J1`, `J2`, `SW2`, `SW101–SW204`, `D1`, `D2`.

## Optional V2.7 Backlog
- Switchable −14/−16 dB broadcast audio pad + ESD/TVS protection at `J301`
- Dedicated reverse-polarity-protected 5 V linear PSU jack + LC Pi filter ahead of `U6.8`
- Evaluate PP/PPS film capacitors (~1 µF) to replace the 4 audio-path `C1812C944J5JLC7805` (no X7R/X5R)
- `AD8139` (2.25 nV/√Hz) upgrade for `AD8138` (requires exposed thermal pad footprint update)
