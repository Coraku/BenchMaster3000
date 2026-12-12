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
| 1 | Wrist | Flexion / extension |
| 2 | Wrist | Radial / ulnar deviation |
| 3 | Index finger | Flexion of the lowest joint (MCP) |
| 4 | Middle finger | Flexion of the lowest joint (MCP) |
| 5 | Ring finger | Flexion of the lowest joint (MCP) |
| 6 | Little finger | Flexion of the lowest joint (MCP) |
| 7 | Thumb | Flexion (lowest flexion joint) |
| 8 | Thumb | Adduction / abduction |

Total: 8 encoders. Always the lowest flexion joint of each finger is used.

### Sensor choice: analog 1D Hall in TO-92 (THT), DRV5055A3

Requirements from Laurin: through-hole (THT) package, at most €2.50 per sensor, cheaper is better.
3D/angle sensors such as the TMAG5273 are SMD only, so the design uses an analog single-axis
linear Hall sensor in TO-92 instead.

Recommended: **TI DRV5055A3QLPG (TO-92, 3.0–3.63 V, ratiometric analog output), about $0.64–0.77.**

- Specified for 3.3 V operation, so it runs directly from the XIAO 3V3 rail.
- Ratiometric: output is VCC/2 at 0 mT, so the ADC (same 3.3 V reference) cancels supply drift.
- Temperature-compensated, 2 mA typical supply current at 3.3 V (8 sensors: about 16 mA).
- Sensitivity at 3.3 V: A1 60 mV/mT (about ±24 mT), A2 30 mV/mT (about ±48 mT),
  A3 15 mV/mT (about ±97 mT), A4 7.5 mV/mT. A3 is the cheapest variant with enough headroom for a
  magnet that sits close. With the 12-bit ADC (about 0.8 mV/LSB) that is still about 19 LSB per mT.
- Buy a few A1 as well (same price) in case the magnet ends up further away and the signal is too small.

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
The legs can be bent 90° so the sensor lies flat on the breakout, or it can stand upright for side-on sensing.

Optional upgrade for the wrist (the most important measurement): use two DRV5055 at 90° per
wrist joint and compute `atan2`. This gives a full, distance-insensitive angle but needs 10
analog channels, so a 16-channel mux (74HC4067) would replace the 8-channel one.

### SMD option kept for reference: TMAG5273

If SMD becomes acceptable later, the TI TMAG5273A1 (SOT-23-6, I²C, 3D with built-in angle engine,
about €0.88–1.06) is the better sensor technically: the angle comes from the ratio of two axes and is
mostly insensitive to distance. It would need an I²C mux (TCA9548A, about €1.24) because all units share one address.

### Reading 8 analog sensors

The distribution board carries an **8:1 analog multiplexer 74HC4051 (Nexperia 74HC4051D, SOIC-16, 2–6 V, about $0.34)**.
The MCU sets 3 select lines (S0–S2) and reads the one common output with one ADC pin.
At 3.3 V the switch resistance is a few hundred Ω, which does not matter because the ADC samples
a low-impedance sensor output. Wait a few µs after switching before sampling.

JLCPCB assembly: no 8:1 analog mux was found as a JLCPCB **Basic** part. All 4051 variants checked
(74HC4051D C9386, 74HCT4051D C87239, CD74HCT4051M C6784, CD4051BNSR C87646, SN74LV4051ANSR C81500,
HGSEMI CD4051BM C507163, 74HC4051BQ C455084) are **Extended** parts. An Extended part does not need a full
reel; JLCPCB charges a one-time feeder loading fee per extended part type (about $3.07 for Economic PCBA,
$1.53 for Standard PCBA, per JLCPCB's price page) plus the part price. Options:
1. Let JLCPCB place 74HC4051D,653 (LCSC C9386, SOIC-16) and pay the fee once.
2. **Chosen (Laurin, 2026-12-12):** leave the mux unpopulated and hand-solder it (SOIC-16 is easy to solder by hand), bought at Mouser
   (74HC4051D,653), or from LCSC, e.g. C9386 or TI CD4051BM96 (C21379, about $0.14; note: CD4051 has a higher
   on-resistance at 3.3 V, which is fine for the ADC but 74HC4051 is the better choice).
3. Drop the mux (see below).

Alternative without mux: run 8 analog lines straight to the anchor. 8 ADC pins + 2 LED pins + 1 power-switch pin
use exactly the 11 header pins D0–D10 of the XIAO (no pin left over), and the anchor-to-distribution cable
needs 10 wires (3V3_SENS, GND, 8 × OUT) instead of 6.

Power: all sensors hang on one switched 3V3 line (P-MOSFET on the anchor, controlled by a GPIO), so the
firmware can turn them off between sessions.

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
- Only the distribution board sits on the back of the hand.

## 3. Feedback LEDs

Decision (Laurin, 2026-12-12): no addressable LEDs. Instead **4 plain SMD LEDs on the anchor board**,
2 green and 2 red: one of each colour left and one right of the MG24, **green on top, red at the bottom**.
The anchor board is then mirror-symmetric and the same board works on the left and the right hand.

- Red: Hubei KENTO **KT-0603R** (LCSC C2286, JLCPCB Basic part), Vf about 1.8–2.4 V.
- Green: Hubei KENTO **KT-0805G** (LCSC C2297, JLCPCB Basic part), emerald green, Vf about 2.6–3.1 V.
  (KT-0603G and the other 0603 greens checked are Extended parts, so the green one is 0805.)
- Driven directly from 3.3 V GPIOs, active high, each LED with its own series resistor.
  Both green LEDs share one GPIO, both red LEDs share another (so 2 GPIOs in total).
  Example values: red 330 Ω (about 3 mA), green 68–100 Ω (about 2–5 mA; the green Vf is close to 3.3 V,
  so it gets a smaller resistor). Tune the brightness on the prototype.
- No VBAT or level-shifting issues any more, because the LEDs run from the GPIOs.

## 4. PCB concept

Three kinds of boards, all on **one 10 × 10 cm board** without tabs or mouse bites; the boards are separated by hand with a Dremel (see 4.4).

```
 forearm / wrist                back of hand                      fingers
+-----------------+   XH-6   +--------------------+   XH-3 x8   +---------+
|  ANCHOR BOARD   |=========>| DISTRIBUTION BOARD |============>| SENSOR  | x8
|  XIAO MG24      |          | 74HC4051 analog    |             | BREAKOUT|
|  battery JST    |          | mux 8:1            |             | DRV5055 |
|  4 LEDs (2G 2R) |          |                    |             | TO-92   |
+-----------------+          +--------------------+             +---------+
```

### 4.1 Anchor board (XIAO MG24 carrier)

- XIAO MG24 soldered flat onto the carrier using its castellated edge pads (Seeed footprint), including the
  battery pads on the underside (BAT+ away from USB, BAT− towards USB).
- Battery (3.7 V, 200 mAh) plugs into a 2-pin JST on the anchor board, which routes it to the XIAO battery
  pads (the XIAO charges it over USB-C).
- 3.3 V (switched), GND, the mux select lines and the analog line are routed cleanly to the board edge.
- P-MOSFET **AO3401A** (SOT-23, LCSC C15127, JLCPCB Basic part, Vgs(th) about 0.9 V) to switch the sensor 3V3 rail from a GPIO.
- Output connector to the distribution board: **6-pin JST XH**: 3V3_SENS (switched), GND, S0, S1, S2, AOUT.
- Pin use on the XIAO (proposal): 3 GPIO for S0–S2, 1 ADC pin for AOUT, 2 GPIO for the LEDs (green, red), 1 GPIO for the sensor power switch.
- 4 LEDs, mirror-symmetric around the XIAO: green top-left and top-right, red bottom-left and bottom-right.
- Keep the whole anchor layout mirror-symmetric (connector on the centre line), so it fits both hands.
  For the distribution board, the finger order is mirrored between hands; the firmware remaps the mux channels with a left/right setting.

### 4.2 Distribution board (back of hand)

- 1 × 6-pin XH input from the anchor.
- 74HC4051D (SOIC-16, hand-soldered), E (enable, active low) to GND, VEE to GND.
- 8 × 3-pin XH outputs: 3V3_SENS, GND, OUT. The 2 wrist encoders also connect here with a short cable back towards the wrist.
- 100 nF on the mux supply, 10 µF bulk on 3V3_SENS.
- Optional: a 1–10 nF capacitor on AOUT as a small anti-alias / ADC charge reservoir.
- Use side-entry headers (S3B-XH-A) to keep the board flat on the glove. Top-entry XH stands about 7 mm tall.

### 4.3 Sensor breakouts (8 identical)

- DRV5055A3 in TO-92 (THT, 3 holes) + 100 nF decoupling (datasheet: at least 10 nF, close to the sensor).
- 3 holes for the connector (3-pin XH, 2.5 mm pitch) or for direct wire soldering.
- Size dominated by the connector: about 12 × 10 mm.
- Mark the sensor centre and the sensing direction on the silkscreen, which helps align the magnet in the TPU holder.

### 4.4 Panel

- Rough area: anchor about 30 × 25 mm, distribution about 45 × 35 mm, 8 breakouts at about 12 × 10 mm each.
  This fits on 100 × 100 mm with space for rails.
- Decision (Laurin, 2026-12-12): **one continuous 100 × 100 mm outline** on Edge.Cuts, no mouse bites, drill rows,
  V-cuts or slots. JLCPCB counts every board that is separable by V-cut, milling or drill holes as a separate design
  and charges extra; one outline without separation features counts as one design
  ([JLCPCB help](https://jlcpcb.com/help/article/different-design-in-your-pcb-files)).
- Sub-boards are drawn as cut lines on the silkscreen. 3 mm cutting lanes between boards, with a copper keepout
  on all layers. Tracks/copper ≥ 1 mm, SMD parts ≥ 2 mm, THT pads ≥ 1.5 mm from the lane edge.
- Cut at home with a Dremel (diamond or fibre-reinforced disc), wet or with a vacuum at the cut, P2/P3 mask and goggles
  (FR4 glass-fibre dust). Cut first, then solder the THT parts. Details: [kicad-tutorial.md](kicad-tutorial.md), section 8.

### Connector notes

- Laurin already has the JST XH connectors, so they are not in the BOM.
- "JST-XHP" is the cable housing (XHP-3, XHP-6). The board headers are B3B-XH-A / B6B-XH-A (top entry)
  or S3B-XH-A / S6B-XH-A (side entry). Crimp contacts: SXH-001T-P0.6.
- XH pitch is 2.50 mm, not 2.54 mm. Use the JST footprint, not a generic 2.54 mm header.
- A 3-pin XH is about 9.9 mm wide, which is large for a finger. If that is too bulky, JST PH (2.0 mm)
  or SH (1.0 mm) would be smaller.

## 5. Glove construction

- Base: nylon cycling glove.
- Holders for the boards and magnets are printed in **TPU 95A directly onto tulle**. This gives a flexible
  mesh that is then glued and/or sewn onto the glove.
- Each encoder needs a magnet holder on one segment and a breakout holder on the next segment.
  The magnet should sit as close to the joint axis as possible, with the sensor facing it at a
  constant distance (about 2–4 mm).
- The anchor board with the XIAO sits on the wrist/forearm like a watch.

## 6. Open questions

- Package: Laurin confirmed THT (the earlier "TFT" was a typo). The sensors are THT. The LEDs are plain SMD LEDs (see section 3). Assembly: JLCPCB places the free Basic parts (passives, LEDs, MOSFET); the mux and the sensors are hand-soldered.
- Wire type between boards (flexible silicone wire, 28–30 AWG, recommended).
