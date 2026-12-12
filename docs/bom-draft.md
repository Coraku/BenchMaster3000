# BenchMaster3000 – BOM draft

Status: draft for review, as of 2026-12-12. **Nothing ordered yet.**
Prices are DigiKey list prices seen on 2026-12-12, in the currency of the page that was checked
(EUR from digikey.de/.at, otherwise USD/CAD as noted). They are a guide only and change often.
All parts below are stocked at DigiKey. Mouser carries the TI, JST and Inolux parts as well.

Concept and reasoning: [design-notes.md](design-notes.md).

## Already available

| Part | Notes |
|------|-------|
| Seeed XIAO MG24 Sense | MCU, BLE, IMU (LSM6DS3), 3.3 V logic, charges a LiPo over USB-C |
| LiPo 3.7 V, 200 mAh | Plugs into the anchor board |

## Recommended parts

| Function | Qty (+spare) | Manufacturer part | Package | Supply | Price (qty 10) | Link |
|----------|-----|-------------------|---------|--------|----------------|------|
| Hall sensor, 3D, angle engine, I²C | 8 (+4) | TI **TMAG5273A1QDBVR** | SOT-23-6 | 1.7–3.6 V | €0.88 (€1.06 at qty 1) | [DigiKey](https://www.digikey.de/en/products/detail/texas-instruments/TMAG5273A1QDBVR/15666887) |
| Hall sensor, higher range (backup if A1 saturates) | 2 | TI TMAG5273A2QDBVR | SOT-23-6 | 1.7–3.6 V | about €1 | [DigiKey](https://www.digikey.co.uk/en/products/detail/texas-instruments/TMAG5273A2QDBVR/15666862) |
| I²C mux, 8 channels | 1 (+1) | TI **TCA9548APWR** | TSSOP-24 | 1.65–5.5 V | €1.24 (€1.68 at qty 1) | [DigiKey](https://www.digikey.at/en/products/detail/texas-instruments/TCA9548APWR/3615448) |
| Addressable RGB LED (WS2812-type, 5 mA/colour) | 3 (+3) | Inolux **IN-PI20TAT5R5G5B** | 2.0 × 2.0 mm SMD | 3.7–5.5 V (see note) | $0.37 ($0.53 at qty 1) | [DigiKey](https://www.digikey.com.mx/en/products/detail/inolux/IN-PI20TAT5R5G5B/14555752) |
| Magnet, finger joints, diametric | 6 (+4) | Radial Magnets **9098** | Ø3 × 2.5 mm, N35SH | – | CAD 0.53 (about €0.35) | [DigiKey](https://www.digikey.ca/en/products/detail/radial-magnets-inc/9098/22935757) |
| Magnet, wrist joints, diametric | 2 (+2) | Radial Magnets **9049** | Ø6 × 2.5 mm, N35SH | – | $0.78 at qty 1 | [DigiKey](https://www.digikey.com/en/products/detail/radial-magnets-inc/9049/6030786) |

### Connectors (JST XH, 2.5 mm pitch)

| Function | Qty | Part | Notes |
|----------|-----|------|-------|
| Anchor → distribution, board side | 2 | S6B-XH-A (side entry) or B6B-XH-A (top entry) | One on each board |
| Distribution → sensor, board side | 16 | S4B-XH-A or B4B-XH-A | 8 on the distribution board, 8 on the breakouts |
| Battery, board side | 1 | Match the battery plug (often JST PH 2.0 mm, S2B-PH-K) | Check the plug on the battery |
| Cable housings | 1 × XHP-6, 16 × XHP-4 | XHP-6, XHP-4 | |
| Crimp contacts | about 80 | SXH-001T-P0.6 | For 26–30 AWG; get spares |

Connector prices are a few cents each (about €0.05–0.30). Not checked line by line yet.

### Passives (0603 suggested)

| Value | Qty | Where |
|-------|-----|-------|
| 100 nF | 8 | 1 per sensor breakout |
| 100 nF | about 5 | Mux, LEDs, anchor |
| 10 µF | 2 | 3V3 bulk on anchor and distribution |
| 4.7 kΩ | 3 | Main I²C pull-ups on anchor, mux RESET pull-up |
| 2.2–4.7 kΩ | 16 | Pull-ups for each of the 8 mux channels |
| 330–500 Ω | 1–2 | LED data series resistor |

## Comparison with the workbook plan (DRV5055)

| | DRV5055A4QDBZR (workbook) | TMAG5273A1 (recommended) |
|---|---|---|
| Type | 1-axis, analog, ratiometric | 3-axis, digital I²C, built-in angle (CORDIC) |
| Package | SOT-23-3 (also TO-92) | SOT-23-6 |
| Supply | 3.0–3.63 V or 4.5–5.5 V | 1.7–3.6 V |
| Range | ±169 mT (A4) | ±40/80 mT (A1), ±133/266 mT (A2) |
| Price (qty 10) | $0.66 | €0.88 |
| Angle from | One field component, nonlinear, distance-sensitive | Ratio of 2 axes, mostly distance-insensitive |
| Wires per sensor | 3 (own ADC pin each) | 4 (shared bus via mux) |
| Extra parts | None | 1 × TCA9548A |
| Link | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DRV5055A4QDBZR/8567410) | [DigiKey](https://www.digikey.de/en/products/detail/texas-instruments/TMAG5273A1QDBVR/15666887) |

## Rough cost (without PCB)

Sensors (12) about €11, mux (2) about €2.50, LEDs (6) about €2.50, magnets (14) about €6,
connectors and passives about €8. **Total about €30** plus shipping (check the free-shipping threshold, or combine with the course group order).

## LED note

The WS2811 itself is a driver IC (SOP-8) for an external RGB LED and is mostly specified for 5 V or 12 V.
The Inolux part has the same kind of driver built in. On the battery (3.0–4.2 V) it runs below its recommended
4.5 V. Data from the 3.3 V GPIO is fine, but blue can get dim when the battery is low. Details in design-notes.md, section 3.
