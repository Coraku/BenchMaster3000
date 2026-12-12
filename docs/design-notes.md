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

The distribution board carries an **8:1 analog multiplexer TI CD74HC4051 (2–6 V, about $0.41)**.
The MCU sets 3 select lines (S0–S2) and reads the one common output with one ADC pin.
At 3.3 V the switch resistance is a few hundred Ω, which does not matter because the ADC samples
a low-impedance sensor output. Wait a few µs after switching before sampling.

Alternative without mux: run 8 analog lines straight to the anchor (the XIAO MG24 has enough
analog-capable pins), but then the anchor-to-distribution cable needs about 12 wires.

Power: all sensors hang on one switched 3V3 line (P-MOSFET on the anchor, controlled by a GPIO), so the
firmware can turn them off between sessions.

## 3. Feedback LEDs

Laurin asked for WS2811, ideally THT. Note that the WS2811 is a separate driver IC (SOP-8) for an external
RGB LED, mostly specified for 5 V or 12 V. The same protocol is available as an LED with the
driver built in (WS2812-type), which saves parts and space.

THT versions are hard to get from DigiKey/Mouser: the only one found, the Adafruit 1938 5 mm
through-hole NeoPixel, costs about €4.55, is specified for 5 V and is out of stock until about March 2027.
Recommended instead: **Inolux IN-PI554FCH** (5050 SMD, WS2812-style protocol, about €0.49).
The 5 × 5 mm package has large pads and is easy to solder by hand, almost like THT.
(The tiny 2020 version, IN-PI20TAT5R5G5B, is an option if space matters more than easy soldering.)

Power and level:

- There is no 5 V rail when running on the battery, so the LEDs are powered from **VBAT (3.0–4.2 V)**.
- The data input needs `V_IH = 0.7 × VDD`. At VBAT = 4.2 V that is 2.94 V, so the 3.3 V GPIO of the MG24
  can drive the data line directly. No level shifter is needed.
- Limitation: these LEDs are specified for about 4.5–5.5 V (the Inolux 2020 datasheet gives an absolute minimum of 3.7 V). At low battery
  (below about 3.6 V) blue gets dim and colours may be wrong. This is accepted for the prototype.
  The firmware can use green/red only, or warn when the battery is low (ADC_BAT pin PD4).
- 100 nF next to each LED and a series resistor (about 330–500 Ω) in the data line.

Placement (proposal): 2–3 LEDs on the anchor board (visible on the wrist), plus an optional footprint on
the distribution board. The data line is daisy-chained (DOUT → DIN).

## 4. PCB concept

Three kinds of boards, all on **one 10 × 10 cm panel**, separated with mouse bites / break-off tabs.

```
 forearm / wrist                back of hand                      fingers
+-----------------+   XH-8   +--------------------+   XH-3 x8   +---------+
|  ANCHOR BOARD   |=========>| DISTRIBUTION BOARD |============>| SENSOR  | x8
|  XIAO MG24      |          | CD74HC4051 analog  |             | BREAKOUT|
|  battery JST    |          | mux 8:1            |             | DRV5055 |
|  2-3 LEDs       |          | (opt. LED)         |             | TO-92   |
+-----------------+          +--------------------+             +---------+
```

### 4.1 Anchor board (XIAO MG24 carrier)

- XIAO MG24 soldered flat onto the carrier using its castellated edge pads (Seeed footprint), including the
  battery pads on the underside (BAT+ away from USB, BAT− towards USB).
- Battery (3.7 V, 200 mAh) plugs into a 2-pin JST on the anchor board, which routes it to the XIAO battery
  pads (the XIAO charges it over USB-C). VBAT is also tapped for the LEDs.
- 3.3 V, GND, the mux select lines, the analog line and the LED data line are routed cleanly to the board edge.
- P-MOSFET (e.g. SOT-23) to switch the sensor 3V3 rail from a GPIO.
- Output connector to the distribution board: **8-pin JST XH**: VBAT, 3V3_SENS (switched), GND, LED_DATA, S0, S1, S2, AOUT.
- Pin use on the XIAO (proposal): 3 GPIO for S0–S2, 1 ADC pin for AOUT, 1 GPIO for LED data, 1 GPIO for the sensor power switch.
- 2–3 addressable LEDs.

### 4.2 Distribution board (back of hand)

- 1 × 8-pin XH input from the anchor.
- CD74HC4051 (TSSOP-16, also available as DIP-16), INH to GND, VEE to GND.
- 8 × 3-pin XH outputs: 3V3_SENS, GND, OUT. The 2 wrist encoders also connect here with a short cable back towards the wrist.
- 100 nF on the mux supply, 10 µF bulk on 3V3_SENS.
- Optional: a 1–10 nF capacitor on AOUT as a small anti-alias / ADC charge reservoir.
- Use side-entry headers (S3B-XH-A) to keep the board flat on the glove. Top-entry XH stands about 7 mm tall.
- Optional LED footprint at the end of the LED chain.

### 4.3 Sensor breakouts (8 identical)

- DRV5055A3 in TO-92 (THT, 3 holes) + 100 nF decoupling (datasheet: at least 10 nF, close to the sensor).
- 3 holes for the connector (3-pin XH, 2.5 mm pitch) or for direct wire soldering.
- Size dominated by the connector: about 12 × 10 mm.
- Mark the sensor centre and the sensing direction on the silkscreen, which helps align the magnet in the TPU holder.

### 4.4 Panel

- Rough area: anchor about 30 × 25 mm, distribution about 45 × 35 mm, 8 breakouts at about 12 × 10 mm each.
  This fits on 100 × 100 mm with space for rails.
- Mouse bites (0.5 mm holes) or V-cuts between the boards.
- To check with the course's group order (PCB feedback 15.12., order 18.12.): whether several
  different boards on one panel are allowed at the 10 × 10 cm price. Some fabs charge extra for this.

### Connector notes

- "JST-XHP" is the cable housing (XHP-3, XHP-8). The board headers are B3B-XH-A / B8B-XH-A (top entry)
  or S3B-XH-A / S8B-XH-A (side entry). Crimp contacts: SXH-001T-P0.6.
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

- Package: Laurin confirmed THT (the earlier "TFT" was a typo). The sensors are THT. The LEDs are 5050 SMD because no THT option is in stock (see section 3). The mux also exists as DIP-16 (CD74HC4051E) if everything should be THT; passives can be 0805/1206 for easy hand soldering.
- Number and position of the LEDs.
- Wire type between boards (flexible silicone wire, 28–30 AWG, recommended).
