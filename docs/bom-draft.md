# BenchMaster3000 – BOM draft

Status: draft for review, as of 2026-12-12. **Nothing ordered yet.**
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
| Hall sensor, linear analog, ±97 mT @ 3.3 V | 8 (+4) | TI **DRV5055A3QLPG** | TO-92 (THT) | hand-soldered | about $0.64–0.77 (DigiKey) | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DRV5055A3QLPG/9371282) |
| Hall sensor, more sensitive (±24 mT), for testing | 4 | TI DRV5055A1QLPG | TO-92 (THT) | hand-soldered | about $0.77 (DigiKey) | [DigiKey](https://www.digikey.com.br/en/products/detail/texas-instruments/DRV5055A1QLPG/9371280) |
| Analog mux 8:1 | 1 (+1) | Nexperia **74HC4051D,653** | SOIC-16 | hand-soldered (Mouser 771-74HC4051D-T) | $0.34 ($0.24 at qty 10) | [Findchips / Mouser](https://findchips.com/search/74HC4051D%2C653) |
| LED green | 2 | Hubei KENTO **KT-0805G** | 0805 | **Basic**, C2297 | about $0.016 | [JLCPCB](https://jlcpcb.com/partdetail/C2297) |
| LED red | 2 | Hubei KENTO **KT-0603R** | 0603 | **Basic**, C2286 | about $0.007 | [JLCPCB](https://jlcpcb.com/partdetail/Hubei_KENTOElec-KT0603R/C2286) |
| P-MOSFET, sensor power switch | 1 | AOS **AO3401A** | SOT-23 | **Basic**, C15127 | a few cents | [JLCPCB](https://jlcpcb.com/partdetail/AO3401A/C15127) |
| Magnet, finger joints, diametric | 6 (+4) | Radial Magnets **9098** | Ø3 × 2.5 mm, N35SH | – | CAD 0.53 (≈ €0.35) | [DigiKey](https://www.digikey.ca/en/products/detail/radial-magnets-inc/9098/22935757) |
| Magnet, wrist joints, diametric | 2 (+2) | Radial Magnets **9049** | Ø6 × 2.5 mm, N35SH | – | $0.78 at qty 1 | [DigiKey](https://www.digikey.com/en/products/detail/radial-magnets-inc/9049/6030786) |

Assembly split (Laurin, 2026-12-12): JLCPCB places only the free Basic parts (resistors, ceramic capacitors,
LEDs, MOSFET). The mux (no 4051-type mux is a JLCPCB Basic part, see design-notes.md section 2) and the THT sensors
are bought separately and hand-soldered (iron or hotplate). Mux alternatives if Mouser is out of stock:
DigiKey TI CD74HC4051PWR (TSSOP-16, $0.41 at qty 10) or CD74HC4051E (DIP-16, €0.69 at qty 10, but large).
Order the mux from Mouser in the same order as the sensors and magnets if possible (DigiKey had 74HC4051D out of stock).

### Connectors

Laurin already has the JST XH parts, so they are not in this BOM. Needed: 1 × 6-pin pair (anchor ↔ distribution),
8 × 3-pin pairs (distribution ↔ sensors), plus the battery connector.

### Passives

Common 0603 values are JLCPCB Basic parts (pick the exact LCSC numbers in the KiCad JLC library when laying out).

| Value | Qty | Where | LCSC (JLC Basic) |
|-------|-----|-------|------------------|
| 100 nF | 8 | 1 per sensor breakout (DRV5055 VCC) | C14663 |
| 100 nF | 2 | Mux VCC, anchor 3V3 | C14663 |
| 10 µF | 2 | 3V3 bulk on anchor, 3V3_SENS bulk on distribution | C19702 |
| 1 kΩ + 1 nF | 1 + 1 | RC at the ADC pin for AOUT (never a cap directly on the sensor output) | C21190, C1588 |
| 10 kΩ | 1 (+3 optional) | Gate pull-up of AO3401A; optional pull-downs on S0–S2 | C25804 |
| 100 Ω | 1 + 2 | Optional gate series resistor; green LED resistors | C22775 |
| 330 Ω | 2 | Red LED resistors | C23138 |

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

Sensors (12) about €8, magnets (14) about €6, mux (2) about €0.60, JLCPCB Basic parts (LEDs, MOSFET, passives)
well under €1 plus the assembly base fee. **Total about €15** plus shipping and the PCB/assembly order.
