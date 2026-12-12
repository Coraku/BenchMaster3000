# Workbook – open items

What is still missing in the [Device Workbook](README.md). The dates in the workbook template are preliminary and not current, so this list has no deadlines.

## Step 1 – Observe and find the problem

- [ ] Add a photo or sketch of the setting (gym, no faces without consent) with a one-line caption
- [ ] Optional: fill the three empty rows of the observation log (at least 20 minutes of observation)
- [ ] Optional: add problem 3 to the decision matrix (it is listed as a problem statement but not scored)
- [ ] Consider the AI feedback: score "Sensing possible" for problem 1 as 4 instead of 5

## Step 2 – Ideate

- [ ] Fill in the bullets the AI flagged as "look at" (scope creep in the final sketch, "Chosen concept and why", check claims yourself) or remove them
- [ ] "Chosen concept and why" says "Magnetic Encoders"; align it with the current design (Hall sensors + neodymium magnets as a kinematic chain)
- [ ] Update the final concept sketch to the current design (IMU at the wrist, 2 encoders at the wrist, 1 per finger, 2 at the thumb)

## Step 3 – Prototype and feedback

- [x] Prototype photos and interview are complete

## Step 4 – Sensing and firmware

- [ ] Add a source for the IMU row (e.g. XIAO MG24 Sense / LSM6DS3 datasheet)
- [ ] Add a source that backs the Hall sensor claim (DRV5055 datasheet, not only the shop page)
- [ ] Add rows for the new parts once chosen (neodymium magnets, WS2811 LEDs as feedback)
- [ ] Update the block diagram: XIAO, 8 Hall sensors, distribution board, WS2811 LEDs, 200 mAh 3.7 V battery, BLE
- [ ] Firmware: read the sensor values the device needs (IMU + Hall sensors)
- [ ] Firmware: give feedback to the user (LED)
- [ ] Firmware: commit the code to the repository and tick the checkbox
- [ ] Fill in "How I checked that the readings are right" (e.g. the existing IMU plot `IMU_Graph_in_g.png`)
- [ ] Fill in "What the AI wrote, what I changed or fixed myself"

## Step 5 – Formative study

- [ ] Fill in "Two patterns I noticed" and "One surprising phenomenon" (waving/greeting looks like the press position)
- [ ] Write the ESM questionnaire draft: 3–5 questions, at least one Likert and one open question, with trigger and what it measures

## Step 6 – PCB

- [ ] Choose parts on Mouser/DigiKey: Hall sensors, WS2811 LEDs, neodymium magnets, JST-XH 2.54 mm connectors
- [ ] Design the panel (10 × 10 cm, break-out): anchor board for the MG24, distribution board for the back of the hand, 8 Hall sensor breakout boards
- [ ] Add schematic and layout screenshots (top and bottom)
- [ ] Fill in the parts table (reference, part with supplier and order no., package, reason)
- [ ] Fill in board size, mounting holes and edge connectors
- [ ] Work through the checklist (DRC, stacking on the XIAO, battery polarity, matriculation number in silkscreen, size limit, Gerber zip)

## Step 7 – Enclosure

- [ ] Model the enclosure / holders (TPU 95A printed on tulle, glued or sewn onto the nylon bike glove)
- [ ] Add a render with caption
- [ ] Fill in the key dimensions table
- [ ] Work through the checklist (size and print-time limit, wall ≥ 1.6 mm, USB-C reachable, matriculation number, STL export)

## Step 8 – Assembly (submission 2)

- [ ] Photos of the finished device and of it worn
- [ ] Link to a video (max. 30 s)
- [ ] "What works" table
- [ ] Problems during assembly and fixes

## Step 9 – Evaluation and reflection (submission 2)

- [ ] Study setup with 2–3 people in the gym
- [ ] ESM results table
- [ ] Three findings
- [ ] What I would change in the next version
- [ ] Reflection on AI use

## AI log

- [ ] Add the remaining AI uses (e.g. Step 2 Sonnet/Opus check is logged; add others such as firmware, PCB, this Markdown conversion)
