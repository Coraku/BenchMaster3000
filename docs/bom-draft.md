# BenchMaster3000 – BOM draft

Status: draft for review, updated 2026-12-13 (no mux, separate LED board, THT sensor capacitors). **Nothing ordered yet.**
Prices are DigiKey list prices seen on 2026-12-12, in the currency of the page that was checked
(EUR from digikey.de/.at, otherwise USD/CAD as noted). They are a guide only and change often.
Mouser carries the TI, JST, Diodes and Inolux parts as well.

Concept and reasoning: [design-notes.md](design-notes.md).

## Already available

| Part | Notes |
|------|-------|
| Seeed XIAO MG24 Sense | MCU, BLE, IMU (LSM6DS3), 3.3 V logic, charges a LiPo over USB-C |
| LiPo 3.7 V, 200 mAh | Plugs into the anchor board |

## Recommended parts

JLCPCB column: **Basic** = no extra fee for JLCPCB assembly. **Extended** = one-time feeder loading fee
per part type (about $3.07 for Economic PCBA), no full reel needed. THT parts (sensors) are hand-soldered.

| Function | Qty (+spare) | Part | Package | JLCPCB / LCSC | Price | Link |
|----------|-----|------|---------|---------------|-------|------|
| Hall sensor, linear analog, ±97 mT @ 3.3 V | 7 (+3) | TI **DRV5055A3QLPG** | TO-92 (THT) | hand-soldered | about $0.64–0.77 (DigiKey) | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DRV5055A3QLPG/9371282) |
| Hall sensor, more sensitive (±24 mT), for testing | 4 | TI DRV5055A1QLPG | TO-92 (THT) | hand-soldered | about $0.77 (DigiKey) | [DigiKey](https://www.digikey.com.br/en/products/detail/texas-instruments/DRV5055A1QLPG/9371280) |
| **Ceramic capacitor 100 nF, THT** (sensor decoupling) | 7 (+3) | TDK **FG18X7R1H104KNT06** (X7R, 50 V, ±10 %) | radial, 2.5 mm lead spacing, 4.0 × 2.5 mm | hand-soldered | £0.12 at qty 10 (£0.21 at qty 1) | [DigiKey](https://www.digikey.co.uk/en/products/detail/tdk/FG18X7R1H104KNT06/5802879) |
| LED green (LED board) | 1 (+1) | Hubei KENTO **KT-0805G** | 0805 | **Basic**, C2297 | about $0.016 | [JLCPCB](https://jlcpcb.com/partdetail/C2297) |
| LED red (LED board) | 1 (+1) | Hubei KENTO **KT-0603R** | 0603 | **Basic**, C2286 | about $0.007 | [JLCPCB](https://jlcpcb.com/partdetail/Hubei_KENTOElec-KT0603R/C2286) |
| P-MOSFET, sensor power switch | 1 | AOS **AO3401A** | SOT-23 | **Basic**, C15127 | a few cents | [JLCPCB](https://jlcpcb.com/partdetail/AO3401A/C15127) |
| Magnet, finger joints, diametric | 6 (+4) | Radial Magnets **9098** | Ø3 × 2.5 mm, N35SH | – | CAD 0.53 (≈ €0.35) | [DigiKey](https://www.digikey.ca/en/products/detail/radial-magnets-inc/9098/22935757) |
| Magnet, wrist, axial (magnet row of 3) | 3 (+2) | Radial Magnets **8004** | Ø6.35 × 5 mm, N35, axial | – | $0.76 at qty 10 ($0.91 at qty 1) | [DigiKey](https://www.digikey.com/en/products/detail/radial-magnets-inc/8004/5400469) |
| Magnet, wrist, diametric (fallback, single magnet) | 1 (+2) | Radial Magnets **9049** | Ø6 × 2.5 mm, N35SH | – | $0.78 at qty 1 | [DigiKey](https://www.digikey.com/en/products/detail/radial-magnets-inc/9049/6030786) |

Assembly split: JLCPCB places only the free Basic parts (SMD resistors and capacitors, LEDs, MOSFET).
The THT sensors and their THT capacitors are hand-soldered. The 74HC4051 mux from the 12.12. draft is **dropped**
(decision 2026-12-13: sensors go directly to the XIAO ADC pins).

Alternative THT 100 nF capacitor with 2.54 mm spacing: KEMET C320C104K5R5TA (X7R, 50 V; CAD 1.45 at qty 10, i.e. about 10× the TDK price,
[DigiKey](https://www.digikey.ca/en/products/detail/kemet/C320C104K5R5TA/818040)). The TDK part is cheaper and smaller;
use a 2.5 mm footprint for it (a KiCad `Capacitor_THT:C_Disc_…_P2.50mm` footprint; check body size against the TDK drawing).

Wrist magnets: the axial magnet row is an untested AI suggestion (see design-notes.md, "Wrist: tolerance against slight twisting").
The 8004 is 5 mm tall and fairly strong; start with a larger air gap. The diametric 9049 stays as a fallback for the single-magnet setup.

### Connectors

Laurin already has the JST XH parts, so they are not in this BOM. Needed: 1 × 5-pin + 1 × 4-pin pair (anchor ↔ distribution),
7 × 3-pin pairs (distribution ↔ sensors), 1 × 3-pin pair (anchor ↔ LED board; the LED board has a second 3-pin footprint on the other side), plus the battery connector.

### Passives

Common 0603 values are JLCPCB Basic parts (pick the exact LCSC numbers in the KiCad JLC library when laying out).

| Value | Qty | Where | LCSC (JLC Basic) |
|-------|-----|-------|------------------|
| 100 nF | 1 | Anchor 3V3 | C14663 |
| 10 µF | 2 | 3V3 bulk on anchor, 3V3_SENS bulk on distribution (optional) | C19702 |
| 10 kΩ | 1 | Gate pull-up of AO3401A | C25804 |
| 100 Ω | 1 (+1 optional) | Green LED resistor (LED board); optional gate series resistor | C22775 |
| 330 Ω | 1 | Red LED resistor (LED board) | C23138 |
| Solder jumper JP1 | 1 | Bridges the MOSFET (source–drain) if the sensors should run always on | – (footprint only) |
| Push button (optional) | 1 | Teach-in button on the free XIAO pin, to GND (internal pull-up); e.g. a 6 × 6 mm THT tactile switch, part not picked yet | – (hand-soldered) |

The sensor decoupling capacitors (100 nF) are THT now (see table above), not JLCPCB parts.
No RC filter at the ADC pins is planned; averaging is done in firmware.

Wiring details per part: [kicad-tutorial.md](kicad-tutorial.md), section 4.

## Sensor options compared (THT, ≤ €2.50)

| | **DRV5055A3QLPG** (recommended) | AH49FZ3-G1 (cheapest) | DRV5055A2QLPG | SS49E | TMAG5273A1 (SMD only, reference) |
|---|---|---|---|---|---|
| Maker | TI | Diodes Inc. | TI | Honeywell | TI |
| Package | TO-92 | TO-92S | TO-92 | TO-92 | SOT-23-6 |
| Supply | 3.0–3.63 V | 3–8 V (3.3 V at the edge) | 3.0–3.63 V | 2.7–6.5 V | 1.7–3.6 V |
| Output | Analog, ratiometric | Analog | Analog, ratiometric | Analog | I²C, 3-axis + angle |
| Range / sensitivity @ 3.3 V | ±97 mT, 15 mV/mT | ±80 mT (specified at 5 V only) | ±48 mT, 30 mV/mT | ±100 mT | ±40/80 mT |
| Price (qty 10) | about $0.64–0.77 | CAD 0.72 (≈ €0.45) | $1.23 | about £6 | €0.88 |
| Verdict | Best value, specified at 3.3 V | OK for tests, less well specified | Fine, but pricier than A3 | Too expensive | Better angle, but not THT |
| Link | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DRV5055A3QLPG/9371282) | [DigiKey](https://www.digikey.ca/en/products/detail/diodes-incorporated/AH49FZ3-G1/4570484) | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DRV5055A2QLPG/9371281) | [DigiKey](https://www.digikey.co.uk/en/products/detail/honeywell-sensing-and-productivity-solutions/SS49E/701361) | [DigiKey](https://www.digikey.de/en/products/detail/texas-instruments/TMAG5273A1QDBVR/15666887) |

## Rough cost (without PCB and connectors)

Sensors (10 A3 + 4 A1 for testing) about €9, magnets (10 finger + 5 axial + 3 diametric wrist) about €9, THT capacitors (10) about €1.50,
JLCPCB Basic parts (LEDs, MOSFET, passives) well under €1 plus the assembly base fee. **Total about €20** plus shipping
and the PCB/assembly order. The mux is no longer needed.
