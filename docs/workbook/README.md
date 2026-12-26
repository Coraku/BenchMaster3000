# Device Workbook

**Ubiquitous Computing · WS 2026/27**

*From a real problem to your own working device – one section per step*

| Field                            | Your entry                                                                     |
|----------------------------------|--------------------------------------------------------------------------------|
| Name                             | Laurin Lack                                                                    |
| Matriculation number             | 2702126                                                                        |
| Device working title             | BenchMaster 3000                                                               |
| Your device in one sentence      | Never hurt yourself during Bench Press again!                                  |
| Where it is worn or used         | During Bench Press (Gym)                                                       |
| Repository link (code, PCB, CAD) | [github.com/Coraku/BenchMaster3000](https://github.com/Coraku/BenchMaster3000) |

Michael Beigl · TECO / Pervasive Computing Systems · Karlsruhe Institute of Technology

## Contents

- [How to use this workbook](#how-to-use-this-workbook)
- [Step 1 – Observe and find the problem](#step-1--observe-and-find-the-problem)
- [Step 2 – Ideate](#step-2--ideate)
- [Step 3 – Prototype and feedback](#step-3--prototype-and-feedback)
- [Step 4 – Sensing and firmware](#step-4--sensing-and-firmware)
- [Step 5 – Formative study](#step-5--formative-study)
- [Step 6 – PCB](#step-6--pcb)
- [Step 7 – Enclosure](#step-7--enclosure)
- [Step 8 – Assembly](#step-8--assembly)
- [Step 9 – Evaluation and reflection](#step-9--evaluation-and-reflection)
- [AI log](#ai-log)
- [10. Fact-checking checklist](#10-fact-checking-checklist)

---

## How to use this workbook

Everyone builds their own device. This workbook documents your path through the nine steps of the exercise. It is part of your oral exam: we discuss your device and this workbook.

- Fill in the grey fields. Replace the grey hints with your text, photos and screenshots. Keep it short: bullets and pictures beat long text.
- There are **two submissions** on ILIAS (preliminary dates), each as PDF named **Matrikelnummer_Workbook.pdf**: **Fri 11.12.2026** (Steps 1–7, plus Gerber zip, BOM and STL) and **Fri 12.2.2027** (the complete workbook). Deadline 23:59, no exceptions. **All dates in this workbook are preliminary**: delivery delays or unfinished exercises can shift them; changes are announced on ILIAS.
- Photos of hand sketches and prototypes are fine (phone camera). Every picture needs a one-line caption.
- Bring your device and the final workbook to the oral exam.

### Working with AI

You may use AI tools for coding, PCB layout, CAD, literature search and wording. That is how devices are built today. What AI cannot do for you, and what we therefore ask for, is evidence from the real world:

- Observing real people and talking to them (Steps 1, 3, 5, 9) must be done by you. Invented observations or interviews are an exam failure.
- Your decisions (which problem, which concept, which sensor) must be yours, with your reasons.
- Every factual claim an AI gives you about the body, sensors or components must be checked in a source you opened yourself. Name the source.
- Code and designs that AI produced must work and you must be able to explain them in the exam.
- Log your AI use in the AI log at the end (one line per use is enough).

*This is why this workbook asks for observations, photos, test results and decisions, and no longer for long persona texts, requirement specifications or cost models: an AI writes those in seconds, but it cannot watch your users.*

### The steps

| Step                           | Phase                | Exercise / date (preliminary) | Submitted with                     |
|--------------------------------|----------------------|-------------------------------|------------------------------------|
| 1 Observe and find the problem | Problem (Empathize)  | Kickoff 3.11., E01 10.11.     | Submission 1 (11.12., preliminary) |
| 2 Ideate                       | Idea                 | E01 10.11.                    | Submission 1 (11.12., preliminary) |
| 3 Prototype and feedback       | Solution Development | E02 25.11.                    | Submission 1 (11.12., preliminary) |
| 4 Sensing and firmware         | Hardware, Software   | E03 take-home from 10.11.     | Submission 1 (11.12., preliminary) |
| 5 Formative study              | Evaluation           | E04 take-home from 1.12.      | Submission 1 (11.12., preliminary) |
| 6 PCB                          | Hardware             | E05 2.12.                     | Submission 1 (11.12., preliminary) |
| 7 Enclosure                    | Enclosure            | E06 8.12.                     | Submission 1 (11.12., preliminary) |
| 8 Assembly                     | Implementation       | E07 9.12., E10 12.1.–3.2.     | Submission 2 (12.2., preliminary)  |
| 9 Evaluation and reflection    | Evaluation           | E09 2.2., take-home           | Submission 2 (12.2., preliminary)  |

---

## Step 1 – Observe and find the problem

> **Phase:** Problem (Empathize – Discover is covered in the lecture) · Kickoff 3.11., Exercise E01 10.11. · Submission 1 (preliminary): Fri 11.12.2026 · about 2 h

The exercise starts with Empathize: you observe real people. Good devices start from a real problem of real people, not from a sensor. A problem statement names the problem, the setting and the user: “Students forget to drink enough water during long library sessions”, not “I build a hydration sensor”.

**What to do**

1. Choose an everyday activity with a health aspect (sleep, sitting, eating, sports, stress, medication, care …).
2. Observe it unobtrusively for at least 20 minutes, at a real place. Note what people do. Mark each note as Pattern (repeats, seen more than twice) or Phenomenon (unusual, surprising).
3. Write 3–4 problem statements: problem + setting + user.
4. In E01, cluster your notes and score your problems in the decision matrix. Choose one.

### Observation log

| When / where | What I saw or heard                         | Pattern or phenomenon                  |
|--------------|---------------------------------------------|----------------------------------------|
| Gym          | People doing their Workouts                 | Controlled, slow movement (pattern)    |
| Gym          | People looking at their Hands / arms / legs | Supervising their actions (phenomenon) |
| Gym          | People looking at their Phones              | Phenomenon                             |
|              |                                             |                                        |
|              |                                             |                                        |
|              |                                             |                                        |

#### Photo or sketch of the setting (no faces without consent)

![[fitness-gym-freihantel.jpg]]

### Problem statements

| #   | Problem                                                                            | Setting                                   | User                             |
|-----|------------------------------------------------------------------------------------|-------------------------------------------|----------------------------------|
| 1   | Doing the Workout Wrong (physical harm), e.g. Wrong wrist position during benching | Gym, training alone, new User             | New, maybe motivated gym member  |
| 2   | Getting distracted by the phone                                                    | Training alone, also blocking the machine | Any gym member                   |
| 3   | Not training enough                                                                | Low motivation, maybe alone               | Any non-hustling gym member      |
| 4   | Doing the Workout non-optimal                                                      | Non-optimal time to gain ratio            | New user or user with bad habits |

### Decision matrix (1 = poor, 5 = good)

| Problem # | Matters to the user | Observed, not assumed | Sensing possible | Doable in one semester | Low risk for users | Sum |
|:---------:|:-------------------:|:---------------------:|:----------------:|:----------------------:|:------------------:|:---:|
| 1         | 5                   | 5                     | 5                | 5                      | 5                  | 25  |
| 4         | 3                   | 4                     | 4                | 4                      | 5                  | 20  |
| 2         | 3                   | 5                     | 5                | 5                      | 5                  | 23  |

#### My chosen problem and why (3 sentences)

*[problem + setting + user, and why this one]*

The Problem that people harm themselves with bad workout habits, especially with a misaligned wrist during benching. The Setting is in a public gym on a bench (so vertically), with the user having to feel little to no interference with his range of motion.

#### Who is my user? (5 lines, based on what you observed – no invented life story)

*[age group, situation, what they do today, what bothers them, what they would not accept]*

Young Adults but no hard limit, active environment, optimally they are prepared (warmed up body, lower risk of tendon/ muscle harm), probably after workday -> tired? Distracted?, bothered maybe by full gym, low energy, but they still want to finish their workout  
-> tired, unfocussed and maybe inexperienced gym-goers would be the main focus, probably highest risk of harm

> [!NOTE]
> **AI:** Do not let an AI invent observations or personas. You may ask an AI to challenge your problem statement (“what is unclear, what is a solution in disguise?”). Log it.

---

## Step 2 – Ideate

> **Phase:** Idea · Exercise E01 10.11. · Submission 1 (preliminary): Fri 11.12.2026 · about 1 h

The 10+10 method: first many different concepts, then many variations of the best one. Sketch by hand; speed and quantity matter, not beauty.

**What to do**

1. Sketch 10 different concepts for your problem in 10 minutes (one per sticky note or box).
2. Pick the 1–4 most promising ones (80:20 rule) and say why.
3. Sketch 10 details or variations of the chosen concept.
4. Draw your final concept with annotations: where on the body, what is sensed, how the user notices it.

### First 10 concepts (photo of your hand sketches)

| | |
|:---:|:---:|
| **1. Reminder (not on the Wrist)**<br><img src="images/step2-concept-01-reminder.png" width="255" alt="Concept 1: Reminder (not on the Wrist)"> | **2. Fixed Wrist**<br><img src="images/step2-concept-02-fixed-wrist.png" width="242" alt="Concept 2: Fixed Wrist"> |
| **3. Strings from the fingers**<br><img src="images/step2-concept-03-strings-fingers.png" width="224" alt="Concept 3: Strings from the fingers"> | **4. Magnets & Hall Effect Sensors**<br><img src="images/step2-concept-04-magnets-hall.png" width="247" alt="Concept 4: Magnets & Hall Effect Sensors"> |
| **5. Spikes**<br><img src="images/step2-concept-05-spikes.png" width="266" alt="Concept 5: Spikes"> | **6. Strings from the Wrist**<br><img src="images/step2-concept-06-strings-wrist.png" width="300" alt="Concept 6: Strings from the Wrist"> |
| **7. Optical Measurement**<br><img src="images/step2-concept-07-optical.png" width="221" alt="Concept 7: Optical Measurement"> | **8. Metal Contacts**<br><img src="images/step2-concept-08-metal-contacts.png" width="233" alt="Concept 8: Metal Contacts"> |
| **9. Automatic Visual Supervision**<br><img src="images/step2-concept-09-visual-supervision.png" width="228" alt="Concept 9: Automatic Visual Supervision"> | **10. Mechanical Strain Gauges**<br><img src="images/step2-concept-10-strain-gauges.png" width="243" alt="Concept 10: Mechanical Strain Gauges"> |

### Chosen concept and why (3 sentences)

*[which concept, which criteria decided]*

**4. Magnetic Encoders**

No Mechanical Interaction mean less impairment, less wear.
Sensor is Cheap and widely used, so I assume it to be robust and reliable.
Would be a satisfactory solution, as it would solve the problem without creating a lot of extra problems.

### 10 variations of the chosen concept (photo)

*[insert photo + caption]*

| | |
|:---:|:---:|
| **The Classic**<br><img src="images/step2-variation-01-classic.png" width="225" alt="Variation: The Classic"> | **3 Points, the Minimalist**<br><img src="images/step2-variation-02-minimalist.png" width="210" alt="Variation: 3 Points, the Minimalist"> |
| **In between, the cryptic**<br><img src="images/step2-variation-03-cryptic.png" width="225" alt="Variation: In between, the cryptic"> | **Active Electromagnets, the Tesla**<br><img src="images/step2-variation-04-tesla.png" width="273" alt="Variation: Active Electromagnets, the Tesla"> |
| **Two IMUs for solving the state estimation, the Different**<br><img src="images/step2-variation-05-different.png" width="238" alt="Variation: Two IMUs, the Different"> | **Over/Under design, the Swapped**<br><img src="images/step2-variation-06-swapped.png" width="246" alt="Variation: Over/Under design, the Swapped"> |

I have to be honest here, the rest were primarily to fill the 10, not really new ideas

| | |
|:---:|:---:|
| **Two magnets on the side, the Duo**<br><img src="images/step2-variation-07-duo.png" width="202" alt="Variation: Two magnets on the side, the Duo"> | **Three Magnets in a non-parallel assortion, the Bent**<br><img src="images/step2-variation-08-bent.png" width="257" alt="Variation: Three Magnets, the Bent"> |
| **„Ball-joint“ Style, the Complex**<br><img src="images/step2-variation-09-complex.png" width="209" alt="Variation: Ball-joint Style, the Complex"> | **One Large Magnet, the Heavy**<br><img src="images/step2-variation-10-heavy.png" width="257" alt="Variation: One Large Magnet, the Heavy"> |

### Final concept sketch with annotations

*[insert annotated sketch: body location, sensed signal, feedback to the user]*

On Wrist, Sensing Wrist position with Hall Effect, Movement of Hands with IMU (if missing, User on Phone!), Finger position with Hall effect (optional, with the IMU overkill. PCB with optional Ports!)

<p align="center"><img src="images/step2-final-concept.png" width="360" alt="Final concept sketch with annotations"></p>

Why Chosen? – Simpler design from the assortion, classic in Data-gloves (proven design), I will return for the 9 other derivations after paper prototyping

### AI check, only after your own 10: ask an AI for 5 more concepts. What did it add that you had not thought of?

*[one or two lines – “nothing useful” is a valid answer]*

**Sonnet 5.5:** bit confused what it shall do, most of the ideas was stuff I already voted out. One good Idea, but for a later phase: maybe some stuff can be hidden in a Wrist Band, common to wear during sports. Generally, the free Model was overwhelmed by giving it the whole file.

**Opus 5.5:**

This did a lot. It also wrote the following summary itself:

> Opus 5.5: added what my 10 lacked: sensing the cause (where the bar sits in the palm, measured with pressure pads) instead of the wrist angle, a thumb-grip check as a more acute safety risk, and *when* to give feedback (a buzz mid-rep could startle). I'm carrying the feedback timing into the Step 3 interview.

It added the following 5 points:

1. **Measure where the bar sits, not the wrist angle.**  
   The wrist bends back because the bar sits too high in the palm, near the fingers instead of over the heel of the hand. Two or three thin pressure pads (FSRs) in a half-glove, one at the heel of the palm and one at the finger base, would show where the load is.
2. **Use only the built-in IMU and the rules of the exercise.**  
   In a good bench press the forearm stays roughly vertical under the bar. If the XIAO sits on the back of the hand, its own IMU can measure the hand's tilt against gravity during the press.
3. **Thumb check before unracking.**  
   A grip without the thumb wrapped around the bar ("suicide grip") is the acute danger on the bench, because the bar can slip onto the chest or neck. A bent wrist mostly causes slow, chronic strain.
4. **Choose when the feedback comes, not just how.**  
   All 10 of your concepts are about sensing, and none is about feedback. A sudden buzz in the middle of a heavy rep could startle a tired beginner, which is your own target user, and that is a safety risk in itself.
5. **Teach-in instead of fixed limits.**  
   Wrist anatomy, glove fit and magnet position change from person to person and between sessions. Before the first set, the user (ideally with a trainer) takes a correct grip and presses a button. The device saves that as "good" and warns only when the grip moves away from it.

It also added what parts I should have a look at in the doc until now:

- **Scope creep in the final sketch**
- **"Chosen concept and why":**
- **Decision matrix:** Problem 1 scores 5/5 on "Sensing possible" before you've tested anything. A 4 is more honest and easier to defend.
- **Check claims yourself:**

I will definitely take these into account, as they appear sensible to me

---

## Step 3 – Prototype and feedback

> **Phase:** Solution Development · Exercise E02 25.11. · Submission 1 (preliminary): Fri 11.12.2026 · about 1 h

A cardboard prototype in real size shows quickly whether placement, size and interaction work. It is built to be thrown away.

**What to do**

1. Build your device from cardboard, tape and paper in real size, including where the electronics, battery and buttons would go.
2. Wear or use it for 10 minutes yourself.
3. Interview a fellow student with the six questions below, using your prototype. Then swap roles.
4. Decide on three changes.

| Photo 1: the prototype | Photo 2: worn or in use |
|:---:|:---:|
| <img src="images/step3-prototype.png" width="283" alt="Photo 1: the cardboard prototype"> | <img src="images/step3-prototype-worn.jpeg" width="351" alt="Photo 2: prototype worn"> |

#### What does this prototype test? (size, placement, interaction …)

Size and Placement, not weight, mainly collision during usage

### Peer interview (about 3 minutes per question)

| Question                                          | Answer of my interviewee                                                        |
|---------------------------------------------------|---------------------------------------------------------------------------------|
| 1 Describe the situation where you would use it.  | Gym, if I don't know how to really do bench pressing as a support or guideline  |
| 2 How would you use the device in that situation? | Put on, look for the light signals, keep right position, react on signals       |
| 3 What is good about it?                          | Flexible, easy to wear, not annoying, adds value for beginners                  |
| 4 What is bad about it?                           | Isn't a glove yet, could be more dynamic and customizable for different persons |
| 5 What is unusual or surprising?                  | Gym as a use case, topic unknown till now                                       |
| 6 Tips for building it?                           | Using a Biking Glove as a Base                                                  |

### Three changes I will make

| #   | Change                                                   | Reason (which observation or answer)                                                      |
|-----|----------------------------------------------------------|-------------------------------------------------------------------------------------------|
| 1   | Use one Base (Bike Glove) for all systems                | Less difference between user and sessions in placement, easier handling                   |
| 2   | Place the chip like a watch but a bit back               | Better placement, less interference while bending the hand                                |
| 3   | Only use sensors + magnets on the upper side of the Hand | Less interference while bending the hand, should still measure the full angle of the hand |

---

## Step 4 – Sensing and firmware

> **Phase:** Hardware, Software · Exercise E03 (XIAO, take-home from 10.11.) · Submission 1 (preliminary): Fri 11.12.2026 · about 4 h

Your device runs on the Seeed Studio XIAO MG24 Sense: Bluetooth LE 5.3, a 6-axis motion sensor (IMU) and an analog microphone on 21 × 17.8 mm. Decide what your device must sense, how, and get it running.

### From phenomenon to sensor

Which phenomenon of the body or the setting shows your problem? Which signal does it produce? Which sensor measures it? Check every claim in a source you opened yourself.

| Phenomenon                                 | Measurable signal                           | Sensor (XIAO built-in or extra)     | Source (link)                                                                       |
| ------------------------------------------ | ------------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------- |
| Position of the Hand / Wrist to the Ground | Relative Position to the Ground (Gravity)   | 6-axis IMU                          | Onboard the MG24<br>https://wiki.seeedstudio.com/xiao_mg24_getting_started/         |
| Relative Position Hand / Wrist             | For fixed magnet on hand: strength magfield | DRV5055A4QLPG<br>Hall Effect Sensor | <https://www.digikey.de/de/products/detail/texas-instruments/DRV5055A4QLPG/9371283> |
|                                            |                                             |                                     |                                                                                     |

#### Block diagram: XIAO, sensors, actuators (LED, vibration …), power, BLE, phone or PC

<p align="center"><img src="images/step4-block-diagram.png" width="281" alt="Block diagram"></p>

### Firmware status

- [x] Blink and Serial output work on my XIAO.
- [ ] I read the sensor values my device needs (IMU and/or microphone and/or extra sensor).
- [ ] My device gives feedback to the user (LED, vibration, BLE message to phone …).
- [x] Code is in my repository (link on the cover page).

#### How I checked that the readings are right (test, plot, comparison)

Plot of IMU 3 axes accelerometer

![[IMU_Graph_in_g.png]]

The Peak around Second 72 was induced by flicking the MG24 lightly


#### What the AI wrote, what I changed or fixed myself

Blink, Serial, IMU sensor check are all example scripts from the libraries, so no AI. But in the scripts, I also just put in the right pins / baud rate, rest is stock.

---

## Step 5 – Formative study

> **Phase:** Evaluation (early) · Exercise E04 (take-home from 1.12.) · Submission 1 (preliminary): Fri 11.12.2026 · about 2 h

Test the idea before the hardware is finished. A think-aloud session with your cardboard prototype shows misunderstandings early. The ESM questionnaire you write now is used again in Step 9.

### Think-aloud session with one person outside the course

#### Task you gave (2–3 sentences, realistic, e.g. “you sit at your desk and get the reminder …”)

Wear the appliance and:

- Use it in everyday activities (shouldn't interfere)
- Use it for bench pressing (should work)

#### Protocol: what the person said and did (bullets)

- Caution: when greeting someone, the hand may be perpendicular to the ground
- Rather give light feedback when things go well? Could be motivating! (not too intrusive!)
- Soft green LED glow

| Two patterns I noticed                                         | One surprising phenomenon                                                                                           |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| - actively looking at the device on the hand                   | when greeting someone, the hand may be perpendicular to the ground -> this may falsely induce an alarm -> edge case! |
| - tension while not knowing how the device will react exactly |                                                                                                                     |

#### One design change based on this session (3–5 sentences: what, which observation, what it should improve)

Only notify the user when the arm is orthogonal to the ground. Here we also noticed that this can happen when for example waving at someone. This generally leads me to double-check (multiple sensor values) when to give feedback at all, and also give softer + also positive feedback

### ESM questionnaire draft (3–5 questions, at least one Likert and one open question)

| Question                                                                             | Type (Likert, yes/no, open) | When asked (trigger)                   | What it measures    |
| ------------------------------------------------------------------------------------ | --------------------------- | -------------------------------------- | ------------------- |
| do you have the feeling, that the device helps you think less about training hazards | Likert                      | after a Set, at the end of the workout | trust in the device |
| do you think the device reacted accordingly                                          | yes/no                      | after the Device actively interrupted  | user satisfaction   |
| what do you think about the method of signaling the device uses                      | open questions              | after the Device actively interrupted  | user satisfaction   |
| did you notice the device regularly in a negative way                                | Likert                      | after the workout                      | distraction         |
| did you feel any changes in comparison to trainings without the device               | open question               | after the workout                      | behavior Changes    |

---

## Step 6 – PCB

> **Phase:** Hardware · Exercise E05 2.12. (with Lecture 08) · Submission 1 (preliminary): Fri 11.12.2026 (with Gerber zip and BOM) · about 3 h

You design a small add-on board that plugs onto your XIAO MG24 Sense and carries what your device needs beyond it (button, LED or vibration, extra sensor, battery connector). Start from the KiCad starter project provided in E05. Your concept, sensors and actuators must be fixed by 2.12. All boards and parts are ordered together on 18.12., so the deadline is fixed: we check every board, and if something must be fixed you get feedback by 15.12. and fix it by 17.12.

| Schematic (screenshot)               | Layout, top and bottom (screenshot)  |
| ------------------------------------ | ------------------------------------ |
| ![[Pasted image 20261227000313.png]] | ![[Pasted image 20261227000517.png]] |
| ![[Pasted image 20261227000353.png]] | ![[Pasted image 20261227000548.png]] |
| ![[Pasted image 20261227000418.png]] | ![[Pasted image 20261227000615.png]] |
|                                      | ![[Pasted image 20261227000709.png]] |

### Parts on my board

| Reference | Part (supplier, order no.) | Package (THT preferred) | Why I need it |
|-----------|----------------------------|-------------------------|---------------|
| U1 | Seeed Studio XIAO MG24 Sense (already available) | Module, through-hole pin rows (DIP footprint) | MCU with BLE, built-in IMU and LiPo charging; reads the 7 Hall sensors on D1–D7 |
| Q1 | P-channel MOSFET Diodes DMG2301L-7 (Mouser 621-DMG2301L-7, DigiKey DMG2301L-7DICT-ND) | SOT-23 | Switches the 3.3 V supply of the Hall sensors (D0 = SENS_EN), so they only draw current while measuring |
| R1 | 10 kΩ, Yageo RC0603FR-0710KL (Mouser 603-RC0603FR-0710KL, DigiKey 311-10.0KHRCT-ND) | 0603 | Gate pull-up of Q1: sensors stay off while the pin is not driven |
| R2 | 100 Ω, Yageo RC0603FR-07100RL (Mouser 603-RC0603FR-07100RL, DigiKey 311-100HRCT-ND) | 0603 | Series resistor between D0 and the gate of Q1 |
| JP1 | Solder jumper (on the PCB, no part) | – | Bypasses Q1 if the sensors should stay on permanently |
| SW1 | Tactile push button 6 × 6 mm (standard part) | THT | Teach-in button on D8: save the current grip as "good" |
| R3 | 10 kΩ, Yageo RC0603FR-0710KL (Mouser 603-RC0603FR-0710KL, DigiKey 311-10.0KHRCT-ND) | 0603 | Pull-down for SW1 |
| C1, C201 | 10 µF X5R, KEMET C0603C106M9PACTU (Mouser 80-C0603C106M9P, DigiKey 399-C0603C106M9PACTUCT-ND) | 0603 | Bulk capacitor on the switched sensor supply (anchor and distribution board) |
| C2 | 100 nF X7R, KEMET C0603C104K5RACTU (Mouser 80-C0603C104K5R, DigiKey 399-C0603C104K5RACTUCT-ND) | 0603 | Decoupling on the anchor board |
| D301 | LED green, Lite-On LTST-C171KGKT (Mouser 859-LTST-C171KGKT, DigiKey 160-1426-1-ND) | 0805 | Positive feedback: grip is good (D9) |
| D302 | LED red, Lite-On LTST-C191KRKT (Mouser 859-LTST-C191KRKT, DigiKey 160-1447-1-ND) | 0603 | Warning: wrist overextended (D10) |
| R301 | 150 Ω, Yageo RC0603FR-07150RL (Mouser 603-RC0603FR-07150RL, DigiKey 311-150HRCT-ND) | 0603 | Series resistor green LED |
| R302 | 330 Ω, Yageo RC0603FR-07330RL (Mouser 603-RC0603FR-07330RL, DigiKey 311-330HRCT-ND) | 0603 | Series resistor red LED |
| Anchor: 5-pin, 4-pin, 2 × 3-pin; J201 (5-pin), J202 (4-pin), J203–J209 (3-pin); J301, J302 (3-pin) | JST XH side entry S5B-XH-A / S4B-XH-A / S3B-XH-A, 2.50 mm pitch (already available) | THT | Cables anchor ↔ distribution (5 + 4 wires), distribution ↔ 7 sensors, anchor ↔ LED board (connector on both sides so the LED board fits either hand) |

Not on the board, wired to it through J203–J209: one TI DRV5055A3QLPG Hall sensor (Mouser 595-DRV5055A3QLPG, DigiKey 296-49443-ND, TO-92 THT) with a 100 nF THT capacitor TDK FG18X7R1H104KNT06 (Mouser 810-FG18X7R1H104KNT6, DigiKey 445-173265-1-ND) soldered directly to its legs, and a Radial Magnets 9098 magnet (Ø3 × 2.5 mm, diametric, DigiKey 469-9098-ND) on the opposite joint segment.

| Board size (mm)                                                                                                                  | Mounting holes                                   | Connectors at board edge                                                                                                                                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Panel 85 × 79 (course limit 90 × 90), cut apart along 3 mm lanes into: anchor 48 × 46, distribution 67 × 30, LED board 32.5 × 12 | None; the boards are held by the printed holders | Anchor: USB-C of the XIAO flush at the proximal edge, 5-pin + 4-pin XH towards the distribution board, one 3-pin XH for the LED board on each side. Distribution: 6 sensor connectors (fingers + thumb) on the distal edge, 5-pin + 4-pin inputs and the wrist sensor on the proximal edge. LED board: one 3-pin XH on each end |

### Checklist before upload

- [x] DRC shows 0 errors.
- [x] Add-on stacks correctly on the XIAO (pin rows checked in the 3D view, not mirrored); USB-C stays free.
- [x] Battery connector polarity checked against the battery datasheet.
- [x] Matriculation number in the silkscreen.
- [ ] Board fits the size limit of the template; outline exported for the enclosure (Step 7).
- [x] Gerber files zipped and uploaded as Matrikelnummer_gerber.zip.

> [!NOTE]
> **AI:** AI may help with the schematic and with reading datasheets. Pin assignments and footprints from an AI must be checked against the datasheet: a wrong pin costs your board.

---

## Step 7 – Enclosure

> **Phase:** Enclosure · Exercise E06 8.12. · Submission 1 (preliminary): Fri 11.12.2026 (with STL) · about 2 h

Model the enclosure around your PCB in Fusion (or another CAD tool). TECO prints all 45 enclosures over the winter break, so the print must be small and simple.

#### Render of the enclosure (with the PCB inside if possible)

*[insert render + caption]*

### Key dimensions

| Item                                 | Dimension (mm) |
|--------------------------------------|----------------|
| Outer size (L × W × H)               |                |
| Inner space for PCB + clearance      |                |
| USB-C opening                        |                |
| Openings for button, LED, microphone |                |
| Strap, clip or mounting              |                |
| Wall thickness                       |                |

### Checklist before upload

- [ ] Enclosure fits the size and print-time limit given in E06.
- [ ] Walls at least 1.6 mm; no large overhangs that need support.
- [ ] USB-C reachable for charging and flashing.
- [ ] Matriculation number embossed on the inside.
- [ ] STL exported in mm and uploaded as Matrikelnummer_enclosure.stl.

---

## Step 8 – Assembly

> **Phase:** Implementation · Soldering practice E07 9.12., Assembly E10 12.1.–27.1., Show & Tell 3.2. · Submission 2 (preliminary): Fri 12.2.2027 · in the exercise

Solder your add-on PCB, stack it with the XIAO, put everything into the printed enclosure and flash your firmware. At the end it must work without the laptop.

| Photo: the finished device | Photo: worn or in use |
|----------------------------|-----------------------|
|                            |                       |

#### Link to a video of the working device (max. 30 seconds)

&nbsp;

### What works

| Function | Works? | Note |
|----------|--------|------|
|          |        |      |
|          |        |      |
|          |        |      |
|          |        |      |
|          |        |      |

#### Problems during assembly and how I fixed them

&nbsp;

---

## Step 9 – Evaluation and reflection

> **Phase:** Evaluation · Exercise E09 2.2., then take-home (3.2.–11.2.) · Submission 2 (preliminary): Fri 12.2.2027 · about 3 h

Test the finished device with 2–3 people in the real setting and use your ESM questionnaire from Step 5. Then look back.

#### Study setup: who, where, how long, which task

&nbsp;

### Results of the ESM questionnaire

| Question | Person 1 | Person 2 | Person 3 |
|----------|----------|----------|----------|
|          |          |          |          |
|          |          |          |          |
|          |          |          |          |
|          |          |          |          |
|          |          |          |          |

#### Three findings

*[1 … 2 … 3 …]*

#### What I would change in the next version

&nbsp;

#### Reflection: where did AI help most, where did it mislead me?

&nbsp;

---

## AI log

One line per use. Add rows as needed.

| Date | Step | Tool | What I asked for | What I checked or changed |
|------|------|------|------------------|---------------------------|
| 24.11.2026 | 2 (AI check) | Claude Sonnet 5.5 and Opus 5.5 (Anthropic) | Read the workbook and complement the current step | Changed nothing, noted the thumb check for the suicide grip |
| 12.12.2026 | 6 (PCB / component selection) | Claude Opus 5.5 (Anthropic) | Which MOSFET is in the BOM and what it is for | Suggested P-channel MOSFET AO3401A (SOT-23, JLCPCB basic part C15127) as a high-side switch that cuts the 3.3 V supply of all 8 Hall sensors when not measuring, so the 200 mAh battery is not drained; switches at 3.3 V gate voltage, driven directly by a GPIO of the MG24. Adopted this design decision |
| 12.12.2026 | all (documentation) | Claude Opus 5.5 (Anthropic) | Convert the workbook from .docx to Markdown, fix spelling, translate the Step 5 protocol to English | Reviewed the list of spelling corrections in the pull request; content otherwise unchanged; approved the translation |
| 12.12.2026 | 6 (component selection, BOM) | Claude Opus 5.5 (Anthropic) | Find suitable Hall sensors, analog mux, LEDs and magnets on Mouser/DigiKey and draft a BOM | Decided myself: THT sensors, max. €2.50 per sensor, hand-solder the mux, plain red/green LEDs instead of WS2811. Datasheet values still to be checked by me during PCB design (open) |
| 12.12.2026 | 6 (PCB) | Claude Opus 5.5 (Anthropic) | Step-by-step KiCad guide for the PCB (anchor, distribution and sensor boards on one panel) | Will follow it while designing; pinout and footprints still to be checked against the datasheets by me (open) |
| 12.12.2026 | all (planning) | Claude Opus 5.5 (Anthropic) | To-do list of what is still missing in the workbook, compared with the template | Set the real deadlines myself; list marks template items vs. AI suggestions |
| 12.12.2026 | 6/7 (sensor placement, holders) | Claude Opus 5.5 (Anthropic) | Realistic magnet-to-sensor distances for the joint encoders | Suggested coupling magnet and DRV5055A3 at each finger joint in a small TPU hinge with a fixed air gap of about 3–4 mm (instead of magnet on the finger segment and sensor on the back of the hand), so the distance stays constant and the angle is measured, not the distance; gap in the A3 sweet spot (min. about 2.5 mm because of saturation, about 1° resolution). Adopted this design decision. Distances are rough estimates; breadboard measurement still open |
| 13.12.2026 | 6/7 (sensor placement, wrist) | Claude Opus 5.5 (Anthropic) | How to keep the wrist Hall sensor usable when the glove twists slightly | Suggested a row of 2–3 axially magnetized Ø6 mm magnets across the back of the hand, same pole facing the sensor, plus a guide in the TPU holder; 3D Hall sensor (TMAG5273) mentioned as alternative, not chosen. Adopted the row idea, but decided myself to use 3 of the small Ø3 mm 9098 magnets instead of Ø6 mm ones (one magnet type for all joints). Not tested yet (open) |
| 13.12.2026 | 6 (PCB, power) | Claude Opus 5.5 (Anthropic) | Can the 8 Hall sensors go directly to the MG24 ADC pins; pin budget and battery life | Decided myself: no mux, sensors directly on ADC pins with a 100 nF capacitor at each sensor; separate LED board with 2 LEDs. Pin budget (then 8 ADC + 2 LED + MOSFET gate = all of D0–D10; later reduced to 7 sensors by me, which frees one pin) and current estimate (about 55–60 mA always-on vs. 10 h+ pulsed) are AI estimates, still to be checked (open) |
| 15.12.2026 | 6 (component selection, BOM) | Claude Opus 5.5 (Anthropic) | Update the BOM after I found out that PCB assembly is not allowed: LEDs and MOSFET from DigiKey/Mouser, with links | My decision: no assembly, resistors from my own SMD sample book. AI suggested Lite-On LTST-C171KGKT (green) / LTST-C191KRKT (red) and Diodes DMG2301L-7 instead of the JLCPCB-only parts, with the same footprints, plus KEMET 0603 capacitors. Stock and prices checked on 15.12.; datasheet values still to be checked by me (fact-check list) |
| 15.12.2026 | 6 (parts list) | Claude Opus 5.5 (Anthropic) | Fill in the course parts list template from my BOM (Mouser and DigiKey order numbers, prices) | I set the quantities and the "standard parts" section myself and edited the list afterwards; order numbers still to be checked by me before the order |
| 15.12.2026 | 6 (PCB) | Claude Opus 5.5 (Anthropic) | How to add the Seeed XIAO library to KiCad; does everything fit on the new 90 × 90 mm limit | Followed the library steps; my decision: no sensor breakout boards, sensors and capacitors are soldered free-wired and mounted in the housing, so only anchor, distribution and LED board are on the PCB |
| 15.12.2026 | 6 (PCB, schematic review) | Claude Opus 5.5 (Anthropic) | Review my anchor board schematic v1 without changing it | Drew the anchor schematic myself. The review found two different 3V3 power symbols (button not connected), a missing footprint, a broken footprint field and the open battery connection; I fixed these myself (local power symbols, battery soldered directly to the XIAO, connector naming L2RfF) |
| 15.12.2026 | 6 (PCB, schematic) | Claude Opus 5.5 (Anthropic) | Draw the distribution and LED board schematics to match my anchor board connectors | Generated schematics (passive distribution board with 7 sensor connectors, LED board with 2 LEDs and 2 connectors), ERC without errors in KiCad 10; connector pinouts follow my anchor board. To be checked by me before the layout |
| 16.12.2026 | 6 (PCB, layout review) | Claude Opus 5.5 (Anthropic) | Review my routed PCB (will it work?) | Placed and routed the PCB myself (PCB_own_routing). The review (ERC/DRC in KiCad 10) found no electrical errors and no unrouted connections; two dangling track stubs were removed and my name and matriculation number added to the silkscreen. Remarks on size, USB access and cut lanes noted, layout left as I designed it |
| 16.12.2026 | 6 (PCB, alternative layout) | Claude Opus 5.5 (Anthropic) | Design and route an alternative layout from the same schematics (PCB_opus_routing) | Placement by Claude, autorouted with Freerouting, DRC clean. Compact boards, USB at the board edge, connectors facing the cable direction, LED board with connectors on opposite sides so the LED order is the same on both hands. I decide which version is submitted |
| 12.12.2026 | all (AI policy) | Claude Opus 5.5 (Anthropic) | Is my way of working with the AI in line with the workbook's AI rules; which AI log entries are missing | Answer: allowed (wording, PCB, literature search), but every AI fact must be checked in a source I open myself and every use logged. Led to the missing log entries and the fact-checking checklist |
| 12.12.2026 | all (fact checking) | Claude Opus 5.5 (Anthropic) | Fact-checking checklist of all factual claims the AI gave me (section 10) | List only; the checking itself is done by me against datasheets and sources (open items stay unticked) |
| 27.12.2026 | 6 (workbook) | Claude Opus 5.5 (Anthropic) | Fill in the Step 6 parts table and the board size / mounting holes / connectors table from my KiCad project and parts list | Checked by me: submitted layout is PCB_opus_routing, D9 = green and D10 = red, SW1 and R3 entries; schematic and layout screenshots and the checklist are my own |
| 27.12.2026 | 1–6 (workbook) | Claude Opus 5.5 (Anthropic) | Double-check Steps 1–6, fix spelling, format Steps 1–6 as PDF | Spelling fixes only (AI, baud rate, edge case, Likert); content remarks were reported to me and changed by me only where I agreed |
|      |      |      |                  |                           |

---

## 10. Fact-checking checklist

Every factual claim an AI gave me about the body, sensors or components must be checked in a source I opened myself (see “Working with AI”). Tick a box only after checking, and write down the source I actually used.

### Hall sensor TI DRV5055A3QLPG (TO-92)

- [ ] Pinout of the TO-92 package (VCC, GND, OUT) and which face senses the field — *look in:* DRV5055 datasheet (TI), pin configuration and sensing direction figure — *source found:* ______
- [ ] Supply range 3.0–3.63 V for the 3.3 V variant — *look in:* DRV5055 datasheet, recommended operating conditions — *source found:* ______
- [ ] Sensitivity and range at 3.3 V: A1 60 mV/mT (±24 mT) vs. A3 15 mV/mT (±97 mT) — *look in:* DRV5055 datasheet, magnetic characteristics — *source found:* ______
- [ ] Ratiometric output, VCC/2 at 0 mT — *look in:* DRV5055 datasheet — *source found:* ______
- [ ] Supply current (AI statements differed: about 2 mA vs. about 6 mA) — *look in:* DRV5055 datasheet, electrical characteristics — *source found:* ______
- [ ] Power-on time (how long to wait after switching the sensor supply on before reading) — *look in:* DRV5055 datasheet — *source found:* ______
- [ ] Decoupling capacitor at VCC (at least 10 nF, 100 nF planned) and no capacitor needed / allowed at the output — *look in:* DRV5055 datasheet, application section — *source found:* ______

### P-MOSFET Diodes DMG2301L-7 (SOT-23, replaces the AO3401A since 15.12.)

- [ ] Fully on at 3.3 V gate drive (Vgs(th) −0.4 to −1.2 V, Rds(on) ≤ 150 mΩ at Vgs = −2.5 V) — *look in:* DMG2301L datasheet (Diodes Inc.) — *source found:* ______
- [ ] SOT-23 pinout (1 = G, 2 = S, 3 = D) and matching KiCad symbol/footprint — *look in:* DMG2301L datasheet, package drawing — *source found:* ______

### Analog mux Nexperia 74HC4051D (SOIC-16)

- [ ] Pinout (S0–S2, Z, Y0–Y7, E, VEE, VCC, GND) — *look in:* 74HC4051 datasheet (Nexperia) — *source found:* ______
- [ ] E (enable) is active low and goes to GND; VEE to GND for 0–3.3 V signals — *look in:* 74HC4051 datasheet, function table — *source found:* ______
- [ ] Works at 3.3 V supply (2–6 V) and switch resistance at 3.3 V is acceptable for the ADC — *look in:* 74HC4051 datasheet — *source found:* ______

### Seeed XIAO MG24 Sense

- [ ] Pinout: which pins are ADC-capable, which can be GPIO for S0–S2, LEDs and the MOSFET — *look in:* Seeed wiki / XIAO MG24 schematic — *source found:* ______
- [ ] Battery pads on the underside (BAT+ / BAT− position and polarity) and that the XIAO charges a LiPo over USB-C — *look in:* Seeed wiki / schematic — *source found:* ______
- [ ] Other underside pads and the footprint for soldering the XIAO flat onto the anchor board — *look in:* Seeed KiCad footprint / wiki — *source found:* ______
- [ ] Antenna position (keep copper and ground pour away from it on the anchor board) — *look in:* Seeed wiki / board drawing — *source found:* ______
- [ ] IMU is an LSM6DS3 (6-axis) — *look in:* Seeed wiki — *source found:* ______

### Connectors and LEDs

- [ ] JST XH pitch is 2.50 mm (not 2.54 mm); header part numbers B3B-XH-A / S3B-XH-A, housings XHP-3 / XHP-6 — *look in:* JST XH datasheet — *source found:* ______
- [ ] Battery connector polarity matches the battery cable — *look in:* battery datasheet / measure — *source found:* ______
- [ ] Green LED Lite-On LTST-C171KGKT and red LED LTST-C191KRKT forward voltage (both about 2.0 V), so the series resistors (150 Ω / 330 Ω) fit; cathode marking for hand-soldering — *look in:* Lite-On datasheets — *source found:* ______

### JLCPCB / ordering

- [ ] No PCB assembly allowed in the course (bare boards only, all parts hand-soldered) — *look in:* course rules / tutors — *source found:* ______
- [ ] Stock of all parts at DigiKey or Mouser on the order day (BOM links) — *look in:* bom-draft.md links — *source found:* ______
- [ ] Rules for panels / several designs on one board / mouse bites and whether it costs extra (and what the course's group order allows) — *look in:* JLCPCB capabilities / FAQ, tutors — *source found:* ______

### Magnets and distances

- [ ] Minimum magnet–sensor distance about 2.5 mm (the A3 saturates closer) — *look in:* magnet datasheet (Radial Magnets 9098) + field calculator, or breadboard measurement — *source found:* ______
- [ ] Sweet spot about 3–5 mm with about 1° resolution — *look in:* field calculator / breadboard measurement — *source found:* ______
- [ ] Field drops to about 1 mT at 15 mm (why a sensor on the back of the hand would not work) — *look in:* field calculator / measurement — *source found:* ______
- [ ] Diametrically magnetized magnet + 1D sensor gives roughly B·sin(θ), close to linear within about ±45° — *look in:* TI application note on angle sensing with linear Hall sensors — *source found:* ______

### Power

- [ ] Battery life estimate with the 200 mAh LiPo (sensors, MCU, BLE, LEDs) — *look in:* own calculation from the checked currents above, later a measurement — *source found:* ______

### Body and exercise (Step 2 AI check and design discussion)

- [ ] Overextension (wrist bent back) is the main posture risk in the bench press, compared to sideways (radial/ulnar) deviation — *look in:* sports medicine / strength training literature — *source found:* ______
- [ ] The wrist bends back because the bar sits too high in the palm (near the fingers instead of over the heel of the hand) — *look in:* coaching / sports science source — *source found:* ______
- [ ] In a good bench press the forearm stays roughly vertical under the bar — *look in:* coaching / sports science source — *source found:* ______
- [ ] The thumbless (“suicide”) grip is the acute danger, a bent wrist mostly causes slow, chronic strain — *look in:* sports medicine / injury source — *source found:* ______
