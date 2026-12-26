# MISRC V2.6 — Multi-Format Analog-Video-Archiv-Revision

Eigenständiges KiCad-10-Projekt auf Basis von [Stefan-Olt/MISRC](https://github.com/Stefan-Olt/MISRC) `hardware/kicad/dev` (`56eec9b`, V2.5), bereinigt und optimiert für rauscharmes Multi-Format-Capturing (VHS, S-VHS, Betamax, U-Matic, Betacam/SP, LaserDisc in PAL/NTSC/NTSC-J) sowie **JLCPCB-4-Layer-PCBA + DigiKey-Split**.

## Format & Mechanik: Warum 150 × 90 mm (statt 100 × 100 mm)?
- Aktuelle Platinengröße: **150,00 × 90,00 mm** (**13.500 mm²**), **4 Kupferlagen**, **1,60 mm** Gesamtdicke.
- Allein die Bauteil-Bounding-Boxes auf `B.Cu` (`J301` 4× RCA = 986 mm², `J1` + `J2` je **51,9 mm**, `7× OS-CON 10×12,6 mm` = 1.037 mm², `J101`/`J201` BNCs = 244 mm²) summieren sich auf **3.997 mm²**; `F.Cu` kommt auf **3.611 mm²**.
- Eine Verkleinerung auf 100 × 100 mm (10.000 mm²) würde die Analog-/Audio-/Digital-Trennung zerstören, ein komplettes Re-Layout aller 328 Footprints/4.496 Leiterbahnelemente erzwingen und die Kompatibilität zu den offiziellen Gehäuseteilen (`misrc_v2.5_case_panels`) brechen.

## Stackup, GND-Planes & Impedanzen
- **Empfohlener JLCPCB-Stackup:** 4-Layer, **1,6 mm**, **1 oz (35 µm)**, **ENIG**, Prepreg ~0,1 mm (z. B. **`JLC04161H-3313`**, entspricht `0,1 / 1,24 / 0,1 mm`, FR4, $\varepsilon_r \approx 4{,}5$).
- **Gefüllte GND-Referenzflächen (alle 4 Lagen, einheitliches `GND`-Netz):**
  - `In2.Cu`: **11.147,7 mm²** (~83 %)
  - `In1.Cu`: **10.451,3 mm²** (~77 %)
  - `B.Cu`: **10.071,3 mm²** (~75 %)
  - `F.Cu`: **7.560,8 mm²** (~56 %)
- **GND-Stitching-Vias:** **1.553 von 1.628 Vias (95,4 %)** sind `GND`-Vias.
- **Impedanz-Check (`F.Cu` über `In1.Cu`, $h = 0{,}1\text{ mm}$, $t = 0{,}035\text{ mm}$, $\varepsilon_r = 4{,}5$, Mikrostreifen):**
  - `w = 0,160 mm` → $Z_0 \approx 49{,}8\,\Omega$ ($\varepsilon_{\text{eff}} = 3{,}40$)
  - `w = 0,338 mm` (Clock `/clk_in`, `CLK`, `SCKI1/2`) → $Z_0 \approx 32{,}2\,\Omega$, $\lambda/10$ bei 40 MHz ≈ **395 mm** (bei 200-MHz-Oberwellen ≈ **79 mm**)
  - `w = 0,500 mm` (RF-Eingangsleitungen) → $Z_0 \approx 24{,}5\,\Omega$, $\lambda/10$ bei 15 MHz ≈ **1.037 mm**
  - *Fazit:* Bei max. 15 MHz Signalbandbreite sind die Leiterbahnen elektrisch extrem kurz (< 0,03 $\lambda$), daher wurden die bewährten symmetrischen HF-Leiterbahnen absichtlich unangetastet gelassen.

## Umgesetzte Änderungen (Git-Historie)
1. **`chore:`** Basisprojekt aus V2.5 (`56eec9b`) als eigenständiges Repo angelegt (`misrc_v2.6.*`), portable `fp-lib-table`/`sym-lib-table` und `.gitignore` ergänzt.
2. **`fix(bom):`**
   - `H1–H9`, `Y2`, `Y3`, `C105–C107`, `C205–C207`, `C303–C304`, `C403–C404`, `J101/2–3`, `J201/2–3` konsequent auf `in_bom=no` / `exclude_from_bom` (sowie `exclude_from_pos_files` bei `H`/`Y`) gesetzt.
   - Wertfeld-Tippfehler bei `L101–L106`, `L201–L206` korrigiert: **`620nF/560nF` → `620nH/560nH`**.
   - Fehlende Metadaten bei `C106, C107, C206, C207` (optional DNP) ergänzt: `CC0603CRNPO9BN1R0` (`0603 C0G/NP0`, `LCSC C277513`).
   - Bestätigt: `R109/R110/R209/R210` (`ARG06BTC4990`) und `R114/R115/R214/R215` (`RT1206BRD076K65L`) sind beide **1206** — kein Mismatch.
3. **`fix(power):`**
   - **`U6` (`LM2662MX/NOPB`) Pin 1 (`FC`) an `+5V` (Pin 8) gelegt** (Schaltplan + `0,25 mm` `F.Cu`-Leiterbahn unter `U6`, min. Via-Clearance `0,349 mm`, alle 4 GND-Zonen neu gefüllt).
   - Verschiebt den Oszillator von **20 kHz (10 kHz Schalten im Audioband!)** auf **150 kHz (~75 kHz Schalten oberhalb des Audiobands)** und erhöht die Filterdämpfung von `L2` (100 µH).
4. **`perf(parts):`**
   - **`D103–D106`, `D203–D206`** (im 7.-Ordnung-HF-Filter): **`BAT54H` (~7,6–10 pF) → `BAS70WS` (`LCSC C77312`, ≤ 2,0 pF, 70 V, 70 mA, SOD-323 pin-kompatibel)**. *(Die Eingangs-Klemmdioden `D101/D102/D201/D202` bleiben `BAT54H` für niedrigeres $V_F$ & höhere Stromfestigkeit.)*
   - **`U2–U5`** (reine 3,3-V-Digitalpuffer): **`74VHC541D,118` → `74LVC541AD,112` (`LCSC C548806`, SOIC-20W pin-kompatibel, $t_{pd,\max}$ 5,1–6,5 ns, ±24 mA, 5,5-V-tolerante Eingänge)**. *(Hinweis für JLCPCB-PCBA: Tape-&-Reel-Variante ist `74LVC541AD,118`.)*
5. **`fix(erc,drc):`**
   - Alle **75** `power:GNDA`-Instanzen (`power_supply`, `input_adc`, `input_adc_CH1`) auf `power:GND` vereinheitlicht → `ERC multiple_net_names = 0`, `DRC net_conflict = 0`.
   - **18** `0,0000 mm`-Arc-Artefakte entfernt (`track_dangling`: `19 → 1`).
   - `F.SilkS` des unbestückten DNP-Footprints `Y2` entfernt (`silk_over_copper`: `5 → 1`, `silk_overlap`: `3 → 0`).
6. **`build(fab):`** Produktionsdaten nach `fab/` exportiert:
   - `fab/misrc_v2.6_gerber.zip` (4 Kupferlagen, Lötstopp, Paste, Silkscreen, Edge.Cuts, Excellon PTH/NPTH in mm)
   - `fab/bom_full.csv` (alle **302** aktiven Bauteile)
   - `fab/bom_jlcpcb_pcba.csv` (**294** Bauteile für JLCPCB-PCBA)
   - `fab/bom_digikey_manual.csv` (**8** Handlöt-/Split-Bauteile: `2× AD9235BRUZ-40`, `6× C1812C944J5JLC7805`)
   - `fab/positions_jlcpcb_all.csv` & `fab/positions_jlcpcb_pcba.csv` (CPL inkl. `FT Rotation Offset`)
   - `fab/drc_report.json` & `fab/erc_report.json`

## Verifizierter Prüfstand
- **DRC (`kicad-cli pcb drc --schematic-parity`):** `0` unverbundene Netze, `0` aktive Fehler (`9` ausgeschlossene `courtyards_overlap` bei alternativen Footprints `Y1–Y3`, `C105/C141`, `C205/C241`, `C302–C305`, `C402–C405`), `0` echte Parity-Fehler (`26` harmlose `footprint_filters_mismatch` auf `H`/`J`-Symbolen).
- **Wichtige Warnung vor Bestellung:** `Y1` (`ECS-TXO-2520-33-400-AN-TR`, `C6239321`) und die 12 `LQW2UA*`-HF-Spulen sind auf LCSC oft knapp — bei Bedarf in den Split übernehmen (DigiKey). **Alle CPL-Rotationen in der JLCPCB-3D-Vorschau manuell prüfen!**

## Wichtige Inbetriebnahme- & Praxis-Hinweise
- **Kanal-Zuordnung:** `J101`/`U102` (`1xx`, Blatt `Input_ADC_CH2`) = **Kanal A (`-a`, `/DA0..11`)**; `J201`/`U202` (`2xx`, Blatt `Input_ADC_CH1`) = **Kanal B (`-b`, `/DB0..11`)**.
- **Spannungen nach `Q1`/`Q2`:** `+5VA` ≈ +4,3…+4,6 V, `-5VA` ≈ −4,0…−4,5 V, **`VDDA` = 3,00 V** (`LT3042`).
- **Audio:** `PCM1802DBR` läuft mit **78.125 Hz** (`40 MHz / 512`, 24-Bit, synchron zum ADC). Für **+4 dBu Broadcast-Decks** externe **−14 bis −16 dB XLR→RCA-Pads** verwenden (0 dBFS an `J301` liegt bei ~+7,4 dBu).
- **AUX (`J5`):** Direkt an `U4` (`74LVC541`, max. 5,5 V, **keine negativen Spannungen**) — H.SW-Pegel immer erst per Oszilloskop prüfen!
- **Anti-Aliasing-Filter (CH1 & CH2):** Mit `BAS70WS` weiterhin `−0,21 dB @ 5 MHz`, `−0,59 dB @ 15 MHz`, **`−30,53 dB @ 20 MHz`**, `−72,96 dB @ 25 MHz` (bei 50-Ω-Abschluss). Ohne ~100-Ω-Querabschluss an `U102`/`U202` rechnerisch +4 dB Peaking um 17 MHz — beim Ersttest kurz per Sinus-Sweep verifizieren.
- **Unangetastet (Guardrails):** Alle C0G/NP0/U2J-Dielektrika, alle 0,1-%-Widerstände, HF-/Diff-Leitungen, Clock-Routing, Pinout von `J1`, `J2`, `SW2`, `SW101–SW204`, `D1`, `D2`.

## Optionales V2.7-Backlog
- Schaltbares Broadcast-Audio-Pad (−14/−16 dB) + ESD/TVS-Schutz an `J301`
- Dedizierte, verpolungssichere 5-V-Linearnetzteil-Buchse + LC-Pi-Filter vor `U6.8`
- Prüfung auf PP/PPS-Folienkondensatoren (~1 µF) als günstigere Alternative für die 4 Audio-`C1812C944J5JLC7805`
- `AD8139` (2,25 nV/√Hz) als Upgrade für `AD8138` (erfordert EP-Thermal-Pad-Footprint!)
