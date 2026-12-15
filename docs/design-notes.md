# BenchMaster3000 – Hardware Design Notes (draft)

Status: concept only, as of 2026-12-12. Nothing is ordered or fabricated yet and there is no KiCad layout.
Parts and prices are in [bom-draft.md](bom-draft.md).

## 1. Goal

A data glove that detects wrist and hand posture during the bench press and gives feedback.
The IMU of the XIAO MG24 Sense sits at the wrist (like a watch, slightly set back onto the forearm).
A chain of magnetic joint encoders measures the hand pose relative to that IMU.

## 2. Sensing concept: magnetic joint encoders

Each encoder is a small diametrically magnetized neodymium magnet on one side of a joint
and a Hall-effect sensor on the other side, close to the joint axis. The field direction seen
by the sensor rotates with the joint, so the joint angle can be read.

| # | Joint | Measured motion |
|---|-------|-----------------|
| 1 | Wrist | Flexion / extension (one sensor with a magnet row, see "Wrist" below) |
| 2 | Index finger | Flexion of the lowest joint (MCP) |
| 3 | Middle finger | Flexion of the lowest joint (MCP) |
| 4 | Ring finger | Flexion of the lowest joint (MCP) |
| 5 | Little finger | Flexion of the lowest joint (MCP) |
| 6 | Thumb | Flexion (lowest flexion joint) |
| 7 | Thumb | Adduction / abduction |

Total: **7 encoders** (Laurin, 2026-12-13; previously 8 with 2 wrist sensors). The split 1 wrist + 4 fingers + 2 thumb
is confirmed by Laurin (2026-12-13). Always the lowest flexion joint of each finger is used.

### Sensor choice: analog 1D Hall in TO-92 (THT), DRV5055A3

Requirements from Laurin: through-hole (THT) package, at most €2.50 per sensor, cheaper is better.
3D/angle sensors such as the TMAG5273 are SMD only, so the design uses an analog single-axis
linear Hall sensor in TO-92 instead.

Recommended: **TI DRV5055A3QLPG (TO-92, 3.0–3.63 V, ratiometric analog output), about $0.64–0.77.**

- Specified for 3.3 V operation, so it runs directly from the XIAO 3V3 rail.
- Ratiometric: output is VCC/2 at 0 mT, so the ADC (same 3.3 V reference) cancels supply drift.
- Temperature-compensated, 2 mA typical supply current at 3.3 V (7 sensors: about 14 mA).
- Sensitivity at 3.3 V: A1 60 mV/mT (about ±24 mT), A2 30 mV/mT (about ±48 mT),
  A3 15 mV/mT (about ±97 mT), A4 7.5 mV/mT. A3 is the cheapest variant with enough headroom for a
  magnet that sits close. With the 12-bit ADC (about 0.8 mV/LSB) that is still about 19 LSB per mT.
- Only the A3 is ordered (7 + 3 spare; Laurin, 2026-12-13). If the signal turns out too small at the final air gap, the A1 (same pinout, ±24 mT) would be the drop-in replacement.

Cheaper alternative: **Diodes AH49FZ3-G1 (TO-92S, 3–8 V, ±80 mT), about CAD 0.72 (≈ €0.45).**
Works at 3.3 V but sits at the bottom of its supply range, sensitivity is only specified at 5 V,
and temperature behaviour is less well documented. Good enough for a first test, DRV5055 is the safer choice.

Rejected: Honeywell SS49E (about £6 at DigiKey, too expensive), AH49E (needs at least 4 V),
Allegro A1308/A1324 (5 V only), TMAG5273 (SMD only, see below).

How the angle is measured: a 1D sensor sees one component of the rotating field, roughly `B·sin(θ)`.
It is close to linear over about ±45° around the zero crossing. So the magnet should be mounted
such that the **neutral joint position gives 0 mT** (output at VCC/2), and each joint is calibrated
(e.g. a teach-in of the extreme positions, then a lookup table or `asin` fit).
Downsides compared to a 3D sensor: the reading also changes if the holder shifts and the magnet
distance changes, and the usable range is smaller. For bench-press wrist posture (a few clear
positions, not exact degrees) this is acceptable.

The TO-92 senses flux perpendicular to its flat face (see the DRV5055 datasheet, figure 6-1).
The legs can be bent 90° so the sensor lies flat in its holder, or it can stand upright for side-on sensing.

### Wrist: tolerance against slight twisting (AI suggestion, 2026-12-13)

Laurin's concern: if the glove twists slightly on the wrist, a single magnet may no longer sit in front of the sensor,
and the sensor becomes useless. Suggestion (from Claude, not yet tested, see AI log):
- Instead of one magnet for the wrist sensor, a **row of 3 magnets across the back of the hand**
  (perpendicular to the forearm), all oriented with **the same pole facing the sensor**.
  Laurin's choice (2026-12-13): the same small diametric Radial Magnets 9098 (Ø3 × 2.5 mm) as at the other joints,
  so only one magnet type is needed (the earlier Ø6 mm axial/diametric options were dropped).
  A small sideways shift then still leaves a magnet in front of the sensor, and the field changes mainly with the
  flexion angle, not with the twist.
- Plus a guide in the TPU holder so the sensor slides along the row instead of slipping off it.
- Test the gap on the breadboard: the small magnets give a weaker field, so the row may need to sit closer than a single large magnet would.
- Not chosen: a 3D Hall sensor (TMAG5273, SMD only), which would be more robust against twisting.

Optional upgrade (not planned): two DRV5055 at 90° per wrist joint and `atan2` for a distance-insensitive angle.
Would need more ADC pins than are free.

### SMD option kept for reference: TMAG5273

If SMD becomes acceptable later, the TI TMAG5273A1 (SOT-23-6, I²C, 3D with built-in angle engine,
about €0.88–1.06) is the better sensor technically: the angle comes from the ratio of two axes and is
mostly insensitive to distance. It would need an I²C mux (TCA9548A, about €1.24) because all units share one address.

### Reading 7 analog sensors: directly on the XIAO ADC pins (decision 2026-12-13)

**Decision (Laurin, 2026-12-13):** no multiplexer. Each DRV5055A3 output goes **directly to its own ADC pin** of the
XIAO MG24 Sense. Each sensor gets a 100 nF ceramic capacitor between VCC and GND right at the sensor
(datasheet: at least 10 nF; never a capacitor directly on the output).

Pin budget (all D0–D10 of the XIAO are analog-capable; the Sense board's IMU and microphone are internal and use no D-pins):

| Use | Pins |
|-----|------|
| 7 sensor outputs (ADC) | 7 |
| LED green, LED red | 2 |
| Gate of the sensor power MOSFET | 1 |
| Free (proposed: teach-in button) | 1 |
| **Total** | **11 = D0–D10** |

Final assignment in Laurin's anchor schematic (2026-12-15): **D0** = MOSFET gate (SENS_EN, via 100 Ω), **D1–D7** = OUT1–OUT7,
**D8** = teach-in button (to 3V3, 10 kΩ pull-down, pressed = HIGH), **D9** = green LED, **D10** = red LED.

With 7 sensors one pin is free. Proposal: route it to a small push button (to GND, internal pull-up) for the
teach-in idea from the workbook, or at least to a solder pad so a button can be added later.

The earlier 74HC4051 mux design (12.12.) is dropped. Consequences: simpler board, no hand-soldered SOIC,
no select lines, but 9 wires (on a 5-pin + a 4-pin XH) from the anchor to the distribution board.

### Power: pulsed sensors with a MOSFET (still open)

Rough estimate (not measured): without pulsing about 55–60 mA in total (7 × about 2 mA sensors + MCU/BLE + LEDs),
i.e. about 2.5–3 h on the 200 mAh battery. With the sensors pulsed via the P-MOSFET (about 10 % on-time) 10 h and more.

Laurin has **not decided** yet whether the MOSFET stays. Recommendation for the single PCB attempt: keep the
P-MOSFET footprint (SOT-23, DMG2301L-7, see BOM) **and add a solder jumper that bridges source and drain**.
Then both options are possible on the same board: MOSFET populated = pulsed; jumper closed = always on (gate pin free).

### Design decision: MCU/IMU stays on the wrist, not on the back of the hand

**Decision (Laurin, 2026-12-12):** The whole system (XIAO MG24 with its IMU, anchor board, battery) is **not**
moved onto the back of the hand. It stays on the wrist/forearm. Laurin's reasoning: the back of the hand
would be the wrong place for the IMU.

Added rationale (not from Laurin, for the workbook):
- The IMU is the forearm reference. It gives the forearm's orientation in space (e.g. detecting that the
  forearm is vertical, as during a bench press rep, which can be used to switch the Hall sensors on).
- The hand angle relative to the forearm comes from the Hall encoder chain (wrist joints first).
- An IMU on the back of the hand would move together with exactly the motion that is to be measured,
  and the reference to the forearm would be lost.
- Only the distribution board (and possibly the LED board) sits on the back of the hand.

## 3. Feedback LEDs

**Decision (Laurin, 2026-12-13):** a **separate small LED board with only 2 LEDs** (1 green, 1 red) instead of 4 LEDs on the
anchor board. The LED board has connector pads **on both sides**; depending on the hand, only the matching one is used.
(Replaces the 12.12. plan of 4 LEDs on the anchor board.)

- Red: Lite-On **LTST-C191KRKT** (0603, 631 nm), Vf about 2.0 V.
- Green: Lite-On **LTST-C171KGKT** (0805, 571 nm), Vf about 2.0 V.
- Both from DigiKey/Mouser and hand-soldered (2026-12-15: no PCB assembly allowed; they replace the JLCPCB Basic parts
  KT-0603R/KT-0805G with the same footprints).
- Driven directly from 3.3 V GPIOs, active high, each LED with its own series resistor on the LED board (from Laurin's sample book):
  red 330 Ω (about 4 mA), green 150 Ω (about 8 mA). Swap the resistor by hand if the brightness is off.
- Connection: 3 wires (LED_G, LED_R, GND) from the anchor board. Both connector positions on the LED board carry the same 3 nets.

## 4. PCB concept

Four kinds of boards, all on **one 90 × 90 mm board** (course limit since 2026-12-15, was 100 × 100 mm) without tabs or mouse bites; the boards are separated by hand with a Dremel (see 4.5).

```
 forearm / wrist                back of hand                      fingers
+-----------------+ XH-5+XH-4+--------------------+ XH-3 + cable +---------+
|  ANCHOR BOARD   |=========>| DISTRIBUTION BOARD |============>| SENSOR  | x7
|  XIAO MG24      |          | passive: power +   |             | DRV5055 |
|  battery JST    |          | 7 signal lines     |             | + 100 nF|
|  DMG2301L + JP1 |          +--------------------+             | no PCB  |
+-----------------+                                             +---------+
        |  XH-3
        v
+-----------------+
|  LED BOARD      |  connectors on both sides
|  1 green, 1 red |
+-----------------+
```

### 4.1 Anchor board (XIAO MG24 carrier)

- XIAO MG24 on pin headers (Laurin, 2026-12-15: SMD symbol with the `XIAO-MG24-DIP` footprint). The battery wires are
  soldered directly to the BAT pads under the XIAO; BAT is not routed on the PCB.
- Keep the XIAO's on-board antenna area free of copper (keepout on all layers).
- Battery (3.7 V, 200 mAh) soldered directly to the XIAO (see above), no connector on the PCB.
- P-MOSFET **DMG2301L-7** (SOT-23, Diodes; replaces the AO3401A, which is not sold at Mouser) switches `3V3_SENS` from a GPIO; 10 kΩ gate pull-up to 3V3 (sensors off by default).
  **Solder jumper JP1 across source–drain** so the sensors can also run without the MOSFET (see section 2, power).
- 10 µF + 100 nF on 3V3.
- Connection to the distribution board: **two JST XH connectors** (Laurin has XH up to 5-pin, 2026-12-13), 9 wires in total:
  - **5-pin `L2RfF_3V3_GND1_D1_D2_D3`**: pin 1 OUT3, 2 OUT2, 3 OUT1, 4 GND, 5 3V3_SENS
  - **4-pin `L2RfF_D4_D5_D6_D7`**: pin 1 OUT7, 2 OUT6, 3 OUT5, 4 OUT4
  - Naming "L2RfF" = left to right from the front (pin n … pin 1). Cables are 1:1 (pin n = pin n).
  Different pin counts on purpose, so the two plugs cannot be swapped (a swapped 5-pin pair could short 3V3_SENS to GND).
  One GND return is enough at about 15 mA.
- Connector to the LED board: **3-pin JST XH `L2RfF_D9_D10_GND1`**: pin 1 GND, 2 LED_R (D10), 3 LED_G (D9).
- Teach-in push button on D8 (to 3V3, 10 kΩ pull-down).
- Pin use: 7 × ADC (sensors), 2 × GPIO (LEDs), 1 × GPIO (MOSFET gate), 1 × button = D0–D10. The order of OUT1–OUT7 is mirrored
  between left and right hand; the firmware remaps it with a left/right setting.

### 4.2 Distribution board (back of hand, passive)

- Schematic: `hardware/benchmaster-glove/PCB-Design/distribution.kicad_sch` (J201–J209, C201).
- 2 XH inputs from the anchor: J201 5-pin and J202 4-pin, same pin numbering as the anchor connectors.
- 7 × 3-pin XH outputs J203–J209: pin 1 3V3_SENS, 2 GND, 3 OUTn (OUT1 … OUT7). The wrist sensor also connects here with a short cable back towards the wrist
  (or, alternatively, directly to the anchor if that is easier to route).
- 10 µF bulk capacitor on 3V3_SENS (0603, optional).
- Only connectors and copper; use side-entry headers (S3B-XH-A, S4B-XH-A, S5B-XH-A) to keep it flat on the glove.
- The 5-pin XH is about 14.9 mm and the 4-pin about 12.4 mm wide.

### 4.3 Sensors: free-wired, no breakout boards (Laurin, 2026-12-15)

- **Decision (Laurin):** no sensor breakout boards. Each DRV5055A3 (TO-92: pin 1 VCC, pin 2 GND, pin 3 OUT) gets its
  **100 nF THT capacitor soldered directly to the legs** (between VCC and GND) and is mounted directly in the housing/holder.
- 3-wire cable from each sensor to a 3-pin XH on the distribution board (pin 1 3V3_SENS, pin 2 GND, pin 3 OUT).
- Insulate the legs with heat-shrink; nothing on the output pin.

### 4.4 LED board

- Schematic: `hardware/benchmaster-glove/PCB-Design/led.kicad_sch` (J301, J302, R301, R302, D301, D302).
- 1 × LTST-C171KGKT (green, 0805) + 150 Ω, 1 × LTST-C191KRKT (red, 0603) + 330 Ω, all hand-soldered.
- Two 3-pin connector footprints J301/J302 (pin 1 GND, 2 LED_R, 3 LED_G), one on each side; only one is used per hand.
- About 15 × 10 mm.

### 4.5 Panel

- Rough area: anchor about 30 × 25 mm, distribution about 40 × 30 mm, LED board about 15 × 10 mm (no sensor breakouts since 2026-12-15).
  This uses about a third of 90 × 90 mm, so it fits easily with 3 mm cut lanes, name/matriculation number and the JLCPCB order number.
- Decision (Laurin, 2026-12-12): **one continuous outline**, now **90 × 90 mm** (course limit 2026-12-15), on Edge.Cuts, no mouse bites, drill rows,
  V-cuts or slots. JLCPCB counts every board that is separable by V-cut, milling or drill holes as a separate design
  and charges extra; one outline without separation features counts as one design
  ([JLCPCB help](https://jlcpcb.com/help/article/different-design-in-your-pcb-files)).
- Sub-boards are drawn as cut lines on the silkscreen. 3 mm cutting lanes between boards, with a copper keepout
  on all layers. Tracks/copper ≥ 1 mm, SMD parts ≥ 2 mm, THT pads ≥ 1.5 mm from the lane edge.
- Cut at home with a Dremel (diamond or fibre-reinforced disc), wet or with a vacuum at the cut, P2/P3 mask and goggles
  (FR4 glass-fibre dust). Cut first, then solder the THT parts. Details: [kicad-tutorial.md](kicad-tutorial.md), section 8.

### Connector notes

- Laurin already has the JST XH connectors, so they are not in the BOM.
- "JST-XHP" is the cable housing (XHP-3, XHP-4, XHP-5). The board headers are B3B/B4B/B5B-XH-A (top entry)
  or S3B/S4B/S5B-XH-A (side entry). All are among the connectors Laurin already has (3-, 4- and 5-pin confirmed). Crimp contacts: SXH-001T-P0.6.
- XH pitch is 2.50 mm, not 2.54 mm. Use the JST footprint, not a generic 2.54 mm header.
- A 3-pin XH is about 9.9 mm wide, which is large for a finger. If that is too bulky, JST PH (2.0 mm)
  or SH (1.0 mm) would be smaller.

## 5. Glove construction

- Base: nylon cycling glove.
- Holders for the boards and magnets are printed in **TPU 95A directly onto tulle**. This gives a flexible
  mesh that is then glued and/or sewn onto the glove.
- Each encoder needs a magnet holder on one segment and a sensor holder (free-wired sensor) on the next segment.
  The magnet should sit as close to the joint axis as possible, with the sensor facing it at a
  constant distance (about 2–4 mm).
- The anchor board with the XIAO sits on the wrist/forearm like a watch.
- **Calibration screws (Laurin, 2026-12-13, note for the housing / Step 7):** the sensor holders get adjustment
  screws so each sensor position can be shifted by about 5 mm ("delta 5 mm") relative to its magnet.
  This allows fine-tuning the air gap / alignment after assembly. To design in Step 7: slot or thread in the TPU holder,
  screw size and how the screw is held in the flexible TPU (e.g. a printed-in nut or heat-set insert in a stiffer part).

## 6. Open questions

- **Number of sensors**: decided 7 (Laurin, 2026-12-13): 1 wrist + 4 fingers + 2 thumb (confirmed).
- Whether the MOSFET is populated (pulsed sensors) or the jumper is closed (always on).
- Package: THT for the sensors and their capacitors. **No PCB assembly** (course rule, 2026-12-15): JLCPCB only makes the bare board, all parts are hand-soldered (SMD 0603/0805 and SOT-23 included).
- Wire type between boards (flexible silicone wire, 28–30 AWG, recommended).
