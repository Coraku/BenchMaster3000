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

### Sensor choice: 3D Hall (TMAG5273) instead of 1D Hall (DRV5055)

The workbook planned the TI DRV5055 (single-axis, analog). It works, but for an angle encoder it has drawbacks:

- It measures one field component only. With a rotating magnet the output follows roughly `B·cos(θ)`,
  so it is nonlinear, ambiguous over a full turn and has poor resolution near the extremes.
- The output also changes with the magnet distance. On a glove the holders shift a little on every rep,
  which shows up as a fake angle change.
- Each sensor needs its own ADC pin and 3 wires (VCC, GND, OUT).

Recommended: **TI TMAG5273A1 (SOT-23-6, I²C, 1.7–3.6 V)**.

- Measures X, Y and Z and has a built-in CORDIC angle engine. The angle comes from the ratio of two
  axes (`atan2`), so it is largely insensitive to distance changes and magnet strength.
- Runs directly from the 3.3 V rail of the XIAO.
- Costs about €0.88–1.06 per piece, so not much more than the DRV5055 (about $0.66–0.79).
- Active current about 2.3 mA, with sleep and wake-up modes (a few µA and below) for duty cycling.
- Range ±40 / ±80 mT (A1 variant). If the magnet sits very close and saturates the sensor, the
  A2 variant (±133 / ±266 mT) is pin-compatible.

The axis pair for the angle is set in a register: X–Y when the magnet rotates above the sensor
(on-axis), X–Z or Y–Z when the sensor sits beside the joint axis. This means the breakout can be
mounted flat or on edge, and the firmware is set to match.

DRV5055 remains the fallback if an analog design is preferred (see section 6).

### Multiple TMAG5273 on one bus

All TMAG5273A1 share the same default I²C address. Instead of reprogramming addresses at every power-up,
the distribution board carries an **I²C multiplexer TI TCA9548A** (8 channels, 1.65–5.5 V).
Each finger gets its own channel, so 8 identical sensors can be used, and the long finger wires are
electrically separated from each other (less bus capacitance per segment).

## 3. Feedback LEDs

Laurin asked for WS2811. Note that the WS2811 is a separate driver IC (SOP-8) for an external
RGB LED, mostly specified for 5 V or 12 V. The same protocol is available as an LED with the
driver built in (WS2812-type), which saves parts and space. Recommended:
**Inolux IN-PI20TAT5R5G5B** (2.0 × 2.0 mm, WS2812-style single-wire protocol, 5 mA per colour).

Power and level:

- There is no 5 V rail when running on the battery, so the LEDs are powered from **VBAT (3.0–4.2 V)**.
- The data input needs `V_IH = 0.7 × VDD`. At VBAT = 4.2 V that is 2.94 V, so the 3.3 V GPIO of the MG24
  can drive the data line directly. No level shifter is needed.
- Limitation: the datasheet recommends 4.5–5.5 V (absolute minimum 3.7 V). At low battery
  (below about 3.6 V) blue gets dim and colours may be wrong. This is accepted for the prototype.
  The firmware can use green/red only, or warn when the battery is low (ADC_BAT pin PD4).
- 100 nF next to each LED and a series resistor (about 330–500 Ω) in the data line.

Placement (proposal): 2–3 LEDs on the anchor board (visible on the wrist), plus an optional footprint on
the distribution board. The data line is daisy-chained (DOUT → DIN).

## 4. PCB concept

Three kinds of boards, all on **one 10 × 10 cm panel**, separated with mouse bites / break-off tabs.

```
 forearm / wrist                back of hand                      fingers
+-----------------+   XH-6   +--------------------+   XH-4 x8   +---------+
|  ANCHOR BOARD   |=========>| DISTRIBUTION BOARD |============>| SENSOR  | x8
|  XIAO MG24      |          | TCA9548A I2C mux   |             | BREAKOUT|
|  battery JST    |          | pull-ups per chan. |             | TMAG5273|
|  2-3 LEDs       |          | (opt. LED)         |             | + 100 nF|
+-----------------+          +--------------------+             +---------+
```

### 4.1 Anchor board (XIAO MG24 carrier)

- XIAO MG24 soldered flat onto the carrier using its castellated edge pads (Seeed footprint), including the
  battery pads on the underside (BAT+ away from USB, BAT− towards USB).
- Battery (3.7 V, 200 mAh) plugs into a 2-pin JST on the anchor board, which routes it to the XIAO battery
  pads (the XIAO charges it over USB-C). VBAT is also tapped for the LEDs.
- 3.3 V, GND, I²C (D4 = SDA, D5 = SCL) and the LED data line are routed cleanly to the board edge.
- 4.7 kΩ pull-ups on the main I²C bus.
- Output connector to the distribution board: **6-pin JST XH**: VBAT, 3V3, GND, SDA, SCL, LED_DATA.
- 2–3 addressable LEDs.
- To check: whether the Sense board's own IMU uses the same I²C pins (no address conflict expected:
  LSM6DS3 = 0x6A/0x6B, TCA9548A = 0x70–0x77, TMAG5273A1 sits behind the mux).

### 4.2 Distribution board (back of hand)

- 1 × 6-pin XH input from the anchor.
- TCA9548A (TSSOP-24), A0–A2 to GND (address 0x70), RESET pulled up.
- 8 downstream channels, each with 2 pull-ups (2.2–4.7 kΩ; lower values for longer wires).
- 8 × 4-pin XH outputs: 3V3, GND, SDA, SCL. The 2 wrist encoders also connect here with a short cable back towards the wrist.
- 100 nF + 10 µF on 3V3.
- Use side-entry headers (S4B-XH-A) to keep the board flat on the glove. Top-entry XH stands about 7 mm tall.
- Optional LED footprint at the end of the LED chain.

### 4.3 Sensor breakouts (8 identical)

- TMAG5273A1 (SOT-23-6) + 100 nF decoupling. INT is not needed (polling) but should be brought to a test pad.
- 4 holes for the connector (4-pin XH, 2.5 mm pitch) or for direct wire soldering.
- Size dominated by the connector: about 14 × 12 mm.
- Mark the sensor centre and the axis directions on the silkscreen, which helps align the magnet in the TPU holder.

### 4.4 Panel

- Rough area: anchor about 30 × 25 mm, distribution about 45 × 35 mm, 8 breakouts at about 14 × 12 mm each.
  This fits on 100 × 100 mm with space for rails.
- Mouse bites (0.5 mm holes) or V-cuts between the boards.
- To check with the course's group order (PCB feedback 15.12., order 18.12.): whether several
  different boards on one panel are allowed at the 10 × 10 cm price. Some fabs charge extra for this.

### Connector notes

- "JST-XHP" is the cable housing (XHP-4, XHP-6). The board headers are B4B-XH-A / B6B-XH-A (top entry)
  or S4B-XH-A / S6B-XH-A (side entry). Crimp contacts: SXH-001T-P0.6.
- XH pitch is 2.50 mm, not 2.54 mm. Use the JST footprint, not a generic 2.54 mm header.
- A 4-pin XH is about 12.4 mm wide, which is large for a finger. If that is too bulky, JST PH (2.0 mm)
  or SH (1.0 mm) would be smaller.

## 5. Glove construction

- Base: nylon cycling glove.
- Holders for the boards and magnets are printed in **TPU 95A directly onto tulle**. This gives a flexible
  mesh that is then glued and/or sewn onto the glove.
- Each encoder needs a magnet holder on one segment and a breakout holder on the next segment.
  The magnet should sit as close to the joint axis as possible, with the sensor facing it at a
  constant distance (about 2–4 mm).
- The anchor board with the XIAO sits on the wrist/forearm like a watch.

## 6. Alternative: analog DRV5055

If I²C turns out to be a problem (e.g. long wires), the DRV5055A4 (SOT-23-3, 3.3 V) can be used on the same
breakout outline. Then each breakout needs 3 wires, the distribution board has no mux and just passes
8 analog lines + power, and the anchor needs 8 ADC pins (the XIAO MG24 has enough: D0–D10 are analog capable).
The angle accuracy is lower, as explained in section 2.

## 7. Open questions

- "TFT package": read as a small SMD package (SOT-23 class) that goes onto the self-made breakout.
  If through-hole (THT) was meant instead, DRV5055 is also available as TO-92, but TMAG5273 is SMD only.
- Number and position of the LEDs.
- Wire type between boards (flexible silicone wire, 28–30 AWG, recommended).
