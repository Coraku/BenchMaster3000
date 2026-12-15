# Workbook – open items

What is still missing in the [Device Workbook](README.md).

**Legend**

- **[WB]** – required by the original workbook template (a field, table or checklist item the course asks for)
- **[+]** – suggestion by Claude (not required by the template, but sensible, e.g. from AI feedback or the new design notes)

## Real deadlines

The dates printed in the workbook template are not the ones that apply. These are:

| What | Deadline |
|------|----------|
| BOM | 15.12.2026 |
| PCB (Gerber) | 16.12.2026 |
| Workbook Steps 1–6 | 27.12.2026 |
| Step 7 + enclosure STL | 17.1.2027 |
| Final submission (complete workbook) | 12.2.2027 |

## Step 1 – Observe and find the problem

- [ ] **[WB]** Photo or sketch of the setting (gym, no faces without consent) with a one-line caption
- [ ] **[+]** Fill the three empty rows of the observation log (the template only asks for at least 20 minutes of observation, not a fixed number of rows)
- [ ] **[+]** Score problem 3 in the decision matrix too (it is a problem statement but not scored)
- [ ] **[+]** Score "Sensing possible" for problem 1 as 4 instead of 5 (AI feedback in Step 2: more honest before anything was tested)

## Step 2 – Ideate

- [x] **[WB]** First 10 concepts, chosen concept, 10 variations, final sketch and AI check are filled in
- [ ] **[+]** Fill in or remove the bullets the AI flagged ("Scope creep in the final sketch", "Chosen concept and why", "Check claims yourself" have no text yet)
- [ ] **[+]** "Chosen concept and why" says "Magnetic Encoders" as a list; the template asks for 3 sentences, so write it as 3 sentences
- [ ] **[+]** Update the final concept sketch (or add a second one) to the current design: IMU at the wrist, 7 Hall encoders (1 wrist with magnet row, 1 per finger, 2 thumb), separate LED board

## Step 3 – Prototype and feedback

- [x] **[WB]** Prototype photos, test question, peer interview and three changes are complete

## Step 4 – Sensing and firmware

- [ ] **[WB]** Source for every claim in the phenomenon table: the IMU row has "/" (e.g. XIAO MG24 Sense wiki / LSM6DS3 datasheet)
- [ ] **[+]** For the Hall row, link the DRV5055 datasheet instead of only the shop page, and update the part to DRV5055A3 (the table still says A4)
- [ ] **[+]** Add rows for the feedback (red/green LEDs) and for the joint angle via magnet + Hall sensor per joint
- [ ] **[WB]** Block diagram: XIAO, sensors, actuators, power, BLE. **[+]** Update it to the current design (7 Hall sensors directly on ADC pins, P-MOSFET power switch with bypass jumper, separate LED board with 2 LEDs, 200 mAh battery)
- [x] **[WB]** Blink and Serial output work
- [ ] **[WB]** Read the sensor values the device needs (software, later)
- [ ] **[WB]** Give feedback to the user (software, later)
- [ ] **[WB]** Code in the repository (software, later)
- [ ] **[WB]** "How I checked that the readings are right" (e.g. the existing IMU plot `IMU_Graph_in_g.png`)
- [ ] **[WB]** "What the AI wrote, what I changed or fixed myself"

## Step 5 – Formative study

- [x] **[WB]** Task, protocol and one design change are filled in
- [ ] **[WB]** "Two patterns I noticed" and "One surprising phenomenon"
- [ ] **[WB]** ESM questionnaire draft: 3–5 questions, at least one Likert and one open question, with trigger and what it measures

## Step 6 – PCB (most important, one chance)

Before the PCB deadline (16.12.):

- [ ] **[WB]** Start from the KiCad starter project of E05. **[+]** Check that the board (now limited to 90 × 90 mm) with anchor, distribution and LED board (no sensor breakouts, sensors are free-wired) fits the course's size limit and is allowed in the group order
- [ ] **[WB]** "Add-on stacks correctly on the XIAO (pin rows checked in the 3D view, not mirrored); USB-C stays free". **[+]** The current design solders the XIAO flat onto the anchor board instead of stacking it; clarify with the tutors that this is fine, and check the pad orientation the same way
- [ ] **[WB]** Battery connector polarity checked against the battery datasheet (and against the XIAO battery pads)
- [ ] **[WB]** Matriculation number in the silkscreen
- [ ] **[WB]** DRC shows 0 errors
- [ ] **[WB]** Board fits the size limit of the template; outline exported for the enclosure (Step 7)
- [ ] **[WB]** Gerber files zipped and uploaded as Matrikelnummer_gerber.zip
- [x] **[+]** Sensor split for the 7 Hall sensors confirmed: 1 wrist + 4 fingers + 2 thumb
- [ ] **[+]** Decide MOSFET (pulsed sensors) vs. always-on; the PCB keeps both options via jumper JP1
- [ ] **[+]** XH footprints with 2.50 mm pitch (not 2.54 mm), sensor names at the distribution connectors J2–J8

In the workbook (by 27.12.):

- [ ] **[WB]** Schematic screenshot
- [ ] **[WB]** Layout screenshots, top and bottom
- [ ] **[WB]** Parts table: reference, part (supplier, order no.), package (THT preferred), why I need it. Source: `docs/bom-draft.md`
- [ ] **[WB]** Board size, mounting holes, connectors at board edge

## Step 7 – Enclosure (by 17.1.)

- [ ] **[WB]** Render of the enclosure with caption
- [ ] **[WB]** Key dimensions table
- [ ] **[WB]** Checklist (size and print-time limit, walls ≥ 1.6 mm, USB-C reachable, matriculation number, STL export)
- [ ] **[+]** Holders in TPU 95A printed on tulle, glued or sewn onto the nylon bike glove
- [ ] **[+]** Calibration screws in the sensor holders to shift each sensor by about 5 mm (Laurin's own design decision, 13.12.; see design-notes.md, section 5)

## Step 8 and 9 (by 12.2.)

- [ ] **[WB]** All fields of Step 8 (photos, video, what works, problems) and Step 9 (study, ESM results, findings, next version, reflection)

## AI log

- [ ] **[WB]** One line per AI use. Still missing: the BOM and PCB design work (sensor choice, mux, LEDs, connectors), the Markdown conversion of the workbook, and any other uses
