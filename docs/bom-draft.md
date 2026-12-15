# BenchMaster3000 – BOM draft

Status: draft for review, updated 2026-12-15. **Nothing ordered yet.**
Change 2026-12-15: the course does **not allow assembled PCBs**. JLCPCB only makes the bare boards; every part is
ordered from DigiKey or Mouser and hand-soldered. Resistors come from Laurin's SMD sample book and are not ordered.
Prices and stock were checked on 2026-12-15 (DigiKey/Mouser product pages, currency as shown on the page). They change often;
check stock again on the order day.

Concept and reasoning: [design-notes.md](design-notes.md).
Course parts list (Exercise 5b, with Mouser and DigiKey order numbers): [parts-list/2702126_parts.xlsx](parts-list/2702126_parts.xlsx).
Quantities there (Laurin, 15.12.): 15 Hall sensors, 15 THT capacitors, 20 magnets.

## Already available

| Part | Notes |
|------|-------|
| Seeed XIAO MG24 Sense | MCU, BLE, IMU (LSM6DS3), 3.3 V logic, charges a LiPo over USB-C |
| LiPo 3.7 V, 200 mAh | Plugs into the anchor board |
| JST XH connectors (3-, 4-, 5-pin) | See *Connectors* below |
| SMD resistors (sample book) | 10 kΩ, 100 Ω, 150 Ω, 330 Ω, see *Passives* below |

## Order list (DigiKey or Mouser)

Order everything from **one** distributor to pay shipping only once. Both links are given for every part.

| Function                                                                       | Qty (+spare) | Part                                                                          | Package                                   | Price (qty 10)            | Stock 15.12.         | Link DigiKey                                                                                  | Link Mouser                                                                                                      |
| ------------------------------------------------------------------------------ | ------------ | ----------------------------------------------------------------------------- | ----------------------------------------- | ------------------------- | -------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Hall sensor, linear analog, ±97 mT @ 3.3 V                                     | 7 (+3)       | TI **DRV5055A3QLPG**                                                          | TO-92 (THT)                               | about $0.64–0.77          | –                    | [DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DRV5055A3QLPG/9371282) | [Mouser](https://www.mouser.de/de/ProductDetail/Texas-Instruments/DRV5055A3QLPG?qs=rrS6PyfT74edxx5gtGLh9w%3D%3D) |
| Ceramic capacitor 100 nF, THT (sensor decoupling)                              | 7 (+3)       | TDK **FG18X7R1H104KNT06** (X7R, 50 V, ±10 %)                                  | radial, 2.5 mm lead spacing, 4.0 × 2.5 mm | £0.12                     | –                    | [DigiKey](https://www.digikey.co.uk/en/products/detail/tdk/FG18X7R1H104KNT06/5802879)         | [Mouser](https://www.mouser.de/de/ProductDetail/TDK/FG18X7R1H104KNT06?qs=qf2ddTMq67WA8sH6FratLA%3D%3D)           |
| LED green (LED board)                                                          | 1 (+2)       | Lite-On **LTST-C171KGKT** (571 nm, Vf 2.0 V typ.)                             | 0805                                      | DK £0.084 / Mouser £0.082 | DK 346k, Mouser 129k | [DigiKey](https://www.digikey.co.uk/en/products/detail/lite-on-inc/LTST-C171KGKT/386799)      | [Mouser](https://www.mouser.de/ProductDetail/859-LTST-C171KGKT)                                                  |
| LED red (LED board)                                                            | 1 (+2)       | Lite-On **LTST-C191KRKT** (631 nm, Vf 2.0 V typ.)                             | 0603                                      | DK $0.104 / Mouser £0.077 | DK 1.4M, Mouser 1.2M | [DigiKey](https://www.digikey.com/en/products/detail/lite-on-inc/LTST-C191KRKT/386837)        | [Mouser](https://www.mouser.de/ProductDetail/859-LTST-C191KRKT)                                                  |
| P-MOSFET, sensor power switch                                                  | 1 (+2)       | Diodes **DMG2301L-7** (−20 V, Vgs(th) −0.4…−1.2 V, Rds(on) ≤ 150 mΩ @ −2.5 V) | SOT-23                                    | DK €0.198 / Mouser £0.116 | DK 145k, Mouser 122k | [DigiKey](https://www.digikey.at/en/products/detail/diodes-incorporated/DMG2301L-7/5768820)   | [Mouser](https://www.mouser.de/ProductDetail/621-DMG2301L-7)                                                     |
| Ceramic capacitor 100 nF (anchor 3V3)                                          | 1 (+4)       | KEMET **C0603C104K5RACTU** (X7R, 50 V)                                        | 0603                                      | DK €0.071 / Mouser €0.08  | DK 685k, Mouser 2.9M | [DigiKey](https://www.digikey.ie/en/products/detail/kemet/C0603C104K5RACTU/1465594)           | [Mouser](https://www.mouser.de/ProductDetail/80-C0603C104K5R)                                                    |
| Ceramic capacitor 10 µF (3V3 / 3V3_SENS bulk)                                  | 2 (+3)       | KEMET **C0603C106M9PACTU** (X5R, 6.3 V)                                       | 0603                                      | DK €0.244 / Mouser €0.235 | DK 32k, Mouser 376k  | [DigiKey](https://www.digikey.ie/en/products/detail/kemet/C0603C106M9PACTU/1950682)           | [Mouser](https://www.mouser.de/c/?q=C0603C106M9PACTU)                                                            |
| Magnet, diametric, for all joints (6 finger/thumb joints + 3 in the wrist row) | 9 (+6)       | Radial Magnets **9098**                                                       | Ø3 × 2.5 mm, N35SH                        | CAD 0.53 (≈ €0.35)        | –                    | [DigiKey](https://www.digikey.ca/en/products/detail/radial-magnets-inc/9098/22935757)         | Not found                                                                                                        |

Notes on the order list:

- **Spares for SMD parts:** 0603/0805 parts are tiny and easy to lose or overheat when hand-soldering, and they cost cents.
  That is why the SMD spares are generous. At qty 10 the price per part is often lower than at qty 3–5, so ordering 10 of each is fine.
- **Magnets:** only DigiKey has the 9098. If the rest is ordered at Mouser, the magnets need a second order (or another source).
- **SMD capacitors:** Laurin's sample book has resistors. If it also has 0603 capacitors (100 nF, 10 µF, ≥ 6.3 V),
  the two capacitor rows can be skipped.
- **Why these parts changed (2026-12-15):** the Hubei KENTO LEDs (KT-0805G, KT-0603R) and the AO3401A were chosen because they were
  free JLCPCB Basic parts. Without JLCPCB assembly that no longer matters. KENTO is not sold at DigiKey/Mouser, and the AO3401A is
  not at Mouser. The new parts keep the **same footprints** (LED 0805 green, LED 0603 red, SOT-23 MOSFET), so the design does not change.
- **MOSFET choice:** the DMG2301L-7 is in stock at both distributors (the first candidates DMG2305UX-7, SI2301CDS and DMP2035U were
  out of stock at one of them on 15.12.). It switches fully at a 3.3 V gate drive (Vgs(th) max −1.2 V). The sensors draw about
  7 × 2 mA = 14 mA, so the voltage drop over Rds(on) is only a few mV.
  SOT-23 pinout: check in the datasheet that it is **1 = G, 2 = S, 3 = D** (same as the AO3401A); this is in the fact-check list.
- **Green LED:** the LTST-C171KGKT has Vf about 2.0 V (the KENTO green had 2.6–3.1 V), so it is clearly brighter at the same resistor.
  The series resistors are now: green **150 Ω** (about 8 mA), red **330 Ω** (about 4 mA). Adjust from the sample book if the brightness is off.

### Connectors

Laurin already has the JST XH parts, so they are not in this BOM. Needed: 1 × 5-pin + 1 × 4-pin pair (anchor ↔ distribution),
7 × 3-pin pairs (distribution ↔ sensors), 1 × 3-pin pair (anchor ↔ LED board; the LED board has a second 3-pin footprint on the other side), plus the battery connector.

### Passives

Resistors come from the SMD sample book (0603 footprints on the PCB; if the book is 0805, use 0805 footprints instead,
**check before drawing the PCB**). Capacitors: see order list.

| Value | Qty | Where | Source |
|-------|-----|-------|--------|
| 100 nF | 1 | Anchor 3V3 | Order list (KEMET C0603C104K5RACTU) |
| 10 µF | 2 | 3V3 bulk on anchor, 3V3_SENS bulk on distribution (optional) | Order list (KEMET C0603C106M9PACTU) |
| 10 kΩ | 1 | Gate pull-up of the P-MOSFET | Sample book |
| 100 Ω | 1 (optional) | Gate series resistor of the P-MOSFET | Sample book |
| 150 Ω | 1 | Green LED resistor (LED board) | Sample book |
| 330 Ω | 1 | Red LED resistor (LED board) | Sample book |
| Solder jumper JP1 | 1 | Bridges the MOSFET (source–drain) if the sensors should run always on | – (footprint only) |
| Push button (optional) | 1 | Teach-in button on the free XIAO pin, to GND (internal pull-up); e.g. a 6 × 6 mm THT tactile switch, part not picked yet | – |

No RC filter at the ADC pins is planned; averaging is done in firmware.
The 74HC4051 mux from the 12.12. draft is **dropped** (decision 2026-12-13: sensors go directly to the XIAO ADC pins).

Alternative THT 100 nF capacitor with 2.54 mm spacing: KEMET C320C104K5R5TA (X7R, 50 V; CAD 1.45 at qty 10, i.e. about 10× the TDK price,
[DigiKey](https://www.digikey.ca/en/products/detail/kemet/C320C104K5R5TA/818040)). The TDK part is cheaper and smaller;
use a 2.5 mm footprint for it (a KiCad `Capacitor_THT:C_Disc_…_P2.50mm` footprint; check body size against the TDK drawing).

Magnets (Laurin, 2026-12-13): only one magnet type, Radial Magnets 9098, for all joints including the wrist row of 3.
The Ø6 mm magnets (8004 axial, 9049 diametric) and the DRV5055A1 test sensors were removed from the BOM.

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

Sensors (15 × DRV5055A3) about €8, magnets (20 × 9098) about €6.60, THT capacitors (15) about €1.50,
LEDs (2 × 3), MOSFET (3) and SMD capacitors (5 + 5) about €3–4 at qty-10 prices. **Total about €21** (see the parts list) plus shipping
(DigiKey and Mouser ship free to Germany above a minimum order value, check the current threshold) and the bare PCB order.
