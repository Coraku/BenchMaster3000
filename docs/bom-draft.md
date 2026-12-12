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

| Function | Qty (+spare) | Manufacturer part | Package | Supply | Price (qty 10) | Link |
|----------|-----|-------------------|---------|--------|----------------|------|
| Hall sensor, linear analog, ±97 mT @ 3.3 V | 8 (+4) | TI **DRV5055A3QLPG** | TO-92 (THT) | 3.0–3.63 V | about $0.64–0.77 | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DRV5055A3QLPG/9371282) |
| Hall sensor, more sensitive (±24 mT), for testing | 4 | TI DRV5055A1QLPG | TO-92 (THT) | 3.0–3.63 V | about $0.77 | [DigiKey](https://www.digikey.com.br/en/products/detail/texas-instruments/DRV5055A1QLPG/9371280) |
| Analog mux 8:1 | 1 (+1) | TI **CD74HC4051PWR** (or CD74HC4051E, DIP-16) | TSSOP-16 | 2–6 V | $0.41 ($0.59 at qty 1) | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/CD74HC4051PWR/480147) |
| Addressable RGB LED (WS2812-type) | 3 (+3) | Inolux **IN-PI554FCH** | 5050 SMD (hand-solderable) | about 4.5–5.5 V nominal, see note | €0.49 (€0.71 at qty 1) | [DigiKey](https://www.digikey.at/en/products/detail/inolux/IN-PI554FCH/7604874) |
| P-MOSFET for sensor power switch | 1 (+1) | any logic-level P-FET in SOT-23 (e.g. DMG2305UX) | SOT-23 | – | about €0.20 | not picked yet |
| Magnet, finger joints, diametric | 6 (+4) | Radial Magnets **9098** | Ø3 × 2.5 mm, N35SH | – | CAD 0.53 (≈ €0.35) | [DigiKey](https://www.digikey.ca/en/products/detail/radial-magnets-inc/9098/22935757) |
| Magnet, wrist joints, diametric | 2 (+2) | Radial Magnets **9049** | Ø6 × 2.5 mm, N35SH | – | $0.78 at qty 1 | [DigiKey](https://www.digikey.com/en/products/detail/radial-magnets-inc/9049/6030786) |

### Connectors (JST XH, 2.5 mm pitch)

| Function | Qty | Part | Notes |
|----------|-----|------|-------|
| Anchor → distribution, board side | 2 | S8B-XH-A (side entry) or B8B-XH-A (top entry) | One on each board |
| Distribution → sensor, board side | 16 | S3B-XH-A or B3B-XH-A | 8 on the distribution board, 8 on the breakouts |
| Battery, board side | 1 | Match the battery plug (often JST PH 2.0 mm, S2B-PH-K) | Check the plug on the battery |
| Cable housings | 1 × XHP-8, 16 × XHP-3 | XHP-8, XHP-3 | |
| Crimp contacts | about 70 | SXH-001T-P0.6 | For 26–30 AWG; get spares |

Connector prices are a few cents each (about €0.05–0.30). Not checked line by line yet.

### Passives (0805 suggested for hand soldering)

| Value | Qty | Where |
|-------|-----|-------|
| 100 nF | 8 | 1 per sensor breakout |
| 100 nF | about 5 | Mux, LEDs, anchor |
| 10 µF | 2 | 3V3 bulk on anchor and distribution |
| 1–10 nF | 1 | Optional, on the mux output (AOUT) |
| 10 kΩ | 1 | Gate pull-up of the sensor power P-FET |
| 330–500 Ω | 1–2 | LED data series resistor |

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

## Rough cost (without PCB)

Sensors (12) about €8, mux (2) about €1, LEDs (6) about €3.50, magnets (14) about €6,
connectors, MOSFET and passives about €8. **Total about €27** plus shipping (check the free-shipping threshold, or combine with the course group order).

## LED note

The WS2811 itself is a driver IC (SOP-8) for an external RGB LED and is mostly specified for 5 V or 12 V.
WS2812-type LEDs have the driver built in. No through-hole version is in stock at DigiKey right now,
so the 5050 SMD part is used (large pads, easy to hand-solder). On the battery (3.0–4.2 V) it runs below its
nominal 5 V. Data from the 3.3 V GPIO is fine, but blue can get dim when the battery is low. Details in design-notes.md, section 3.
