# PCB versions (16.12.2026)

Name: Laurin Lack, matriculation number 2702126 (also on the silkscreen of both boards).

| Folder | What it is |
|---|---|
| `PCB-Design/` | Laurin's original working project, unchanged. |
| `PCB_own_routing/` | Laurin's placement and routing, prepared for submission: name + matriculation number on the silkscreen, two dangling track stubs removed, U1 reference text 0.8 mm, library paths relative (`${KIPRJMOD}/../../libs`). Gerbers: `gerber/` and `2702126_PCB_own_routing_gerber.zip`. |
| `PCB_opus_routing/` | Alternative layout by Claude from the same schematics, autorouted with Freerouting 2.4.1. Gerbers: `gerber/` and `2702126_PCB_opus_routing_gerber.zip` (Gerbers only, for the manufacturer). Course submission: `2702126_PCB_opus_routing_submission.zip` (Gerbers + KiCad project with libs + schematic PDF). |

Both use the same schematics (anchor, distribution, LED board) and the same footprints.

## Checks (KiCad 10.0.9, `kicad-cli`)

- ERC: 0 errors.
- DRC with schematic parity: 0 unconnected pads, 0 clearance / track / via / hole errors.
- Remaining messages, both versions:
  - `net_conflict` "No pad found for pin 23-32": the XIAO footprint on the board has only pads 1-22. Pins 23-32 (battery pads, bottom pads) are unconnected in the schematic, so this is harmless.
  - `lib_footprint_mismatch` for the XIAO: the footprint was edited on the board (see above).
  - `lib_footprint_issues`: only shows up where the standard KiCad libraries are not installed (CI container); not a board problem.
  - `PCB_own_routing` only: silkscreen warnings (silk over pads, overlapping reference texts, U1 outline over the board edge). The manufacturer clips silk on pads, so these are cosmetic.

## Rules used

Track/clearance 0.2 mm min (opus version routes 0.25 mm), via 0.6/0.3 mm, hole to hole 0.5 mm, copper to edge 0.5 mm. One GND zone per sub-board (GND1, GND_D, GND_L) on both layers in the opus version.

## PCB_opus_routing layout

Panel 85 × 79 mm, one outline, no mouse bites. Sub-boards are separated by 3 mm cut lanes (rule areas without copper) and silkscreen lines; cut with the Dremel.

- **Distribution (67 × 30 mm, back of hand):** six sensor connectors on the distal edge (fingers + thumb), inputs J202 (4-pin), J201 (5-pin) and the wrist sensor J203 on the proximal edge. All sensor connectors have the same pinout, so the firmware maps connector to finger per hand: right hand thumbs on the two leftmost connectors, left hand thumbs on the two rightmost.
- **Anchor (48 × 46 mm, wrist):** XIAO with USB-C flush at the proximal board edge (plug reachable). 4-pin and 5-pin connectors face the distribution board, in the same left/right order as J202/J201. LED connectors on both sides face outward. No copper pour and no tracks at the XIAO end opposite the USB (assumed antenna end) and between it and the connectors. Button SW1 at the right edge, jumper JP1 accessible next to Q1.
- **LED board (32.5 × 12 mm):** J301 on the left edge facing left, J302 on the right edge facing right, LEDs stacked (green D301 top, red D302 bottom). The board is used without rotating it on both hands (plug into the connector that faces the anchor), so the LED order is the same on both hands.

## Cables

All board-to-board connections are face to face (both connectors face each other). With the 1:1 convention (pin n to pin n), the wires therefore cross inside the cable: pin 1 of one plug sits on the opposite side of pin 1 of the other plug. A straight, ready-made "reverse" cable would swap 3V3_SENS and OUT3. Check every cable with a multimeter before plugging it in.
