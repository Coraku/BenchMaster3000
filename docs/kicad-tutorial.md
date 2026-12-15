# KiCad-Tutorial für den BenchMaster3000-Dataglove

Für Einsteiger, die KiCad noch nie benutzt haben. Zugeschnitten auf genau unser Design aus
[design-notes.md](design-notes.md) und [bom-draft.md](bom-draft.md). Stand 15.12.2026, KiCad 10.

Ziel: ein Projekt mit drei Platinen (Anker-/Mount-Platine am Handgelenk, Verteiler-Platine auf dem Handrücken, LED-Platine
neben der Anker-Platine) auf einer
90 × 90 mm Platine (Kurs-Limit seit 15.12., vorher 100 × 100). **Keine Bestückung durch JLCPCB** (im Kurs nicht erlaubt, 15.12.): JLCPCB liefert nur die nackte Platine,
alle Bauteile (auch SMD-LEDs, MOSFET, 0603-Teile) lötest du selbst. Bauteile: DigiKey/Mouser laut [bom-draft.md](bom-draft.md),
Widerstände aus deinem SMD-Sample-Book.

> **Stand 15.12.2026 (Laurins Design):** Es gibt **keine Sensor-Breakouts** mehr. Die 7 Hall-Sensoren werden mit ihrem
> 100-nF-Kondensator frei verdrahtet (direkt an die Beinchen gelötet) und direkt im Housing befestigt, siehe Abschnitt 4.3.
> Auf der Platine sind nur Anker, Verteiler und LED-Platine.

> ⚠️ **Bevor du das Panel zeichnest, Abschnitt 8 lesen.** JLCPCB berechnet Aufpreis, wenn mehrere
> verschiedene Platinen mit Ausbrech-Stegen/Mousebites in einer Gerber-Datei liegen.

---

## 1. Was du brauchst

| Was | Woher | Wofür |
|-----|-------|-------|
| **KiCad 10** (aktuell 10.0.x) | [kicad.org/download](https://www.kicad.org/download/) | Schaltplan + Layout |
| Plugin **Fabrication Toolkit** | in KiCad: *Plugin and Content Manager* | Gerber-Dateien im JLCPCB-Format mit einem Klick |
| Plugin **KiKit** (optional) | *Plugin and Content Manager* (+ `pip install kikit`) | Mousebites/Panel, falls du doch automatisch panelisieren willst |
| **Seeed XIAO Footprint** | [Seeed OPL_Kicad_Library](https://github.com/Seeed-Studio/OPL_Kicad_Library) | Symbol + SMD-Footprint für den XIAO (alle XIAO, auch MG24, haben denselben Footprint) |
| Datenblätter | TI DRV5055, Diodes DMG2301L, TDK FG18, Lite-On LTST-C171KGKT / LTST-C191KRKT | Pinbelegungen prüfen |

**Begriffe**, die dir ständig begegnen:
- **Symbol**: das Schaltzeichen im Schaltplan.
- **Footprint**: die Kupfer-Pads/Löcher auf der Platine. Jedes Symbol bekommt genau einen Footprint.
- **Netz**: eine elektrische Verbindung (z. B. `GND`, `3V3_SENS`).
- **Ratsnest**: dünne Linien im Layout, die zeigen, welche Pads noch verbunden werden müssen.
- **DRC / ERC**: automatische Prüfung von Layout bzw. Schaltplan.

## 2. Projekt anlegen

1. KiCad starten → *File → New Project* → Ordner `hardware/benchmaster-glove` im Repo.
2. Es entstehen `.kicad_pro`, `.kicad_sch` (Schaltplan) und `.kicad_pcb` (Layout).
3. **Seeed-Library einbinden.** Aus dem ZIP brauchst du nur den Ordner **`Seeed Studio XIAO Series Library`**,
   alle anderen Ordner (`XIAO Family`, Grove, Wio, …) nicht.
   1. Ordner `hardware/libs/` im Repo (so liegt es bei dir schon, das Projekt liegt in `hardware/benchmaster-glove/PCB-Design/`):
      - die Datei `Seeed_Studio_XIAO_Series.kicad_sym` hineinkopieren (Symbole),
      - einen Ordner **`Seeed_Studio_XIAO_Series.pretty`** anlegen und `XIAO-MG24-SMD.kicad_mod` hineinkopieren
        (gern auch `XIAO-MG24-DIP.kicad_mod`). KiCad erkennt Footprint-Bibliotheken nur als Ordner mit der Endung `.pretty`.
   2. *Preferences → Manage Symbol Libraries* → Tab **Project Specific Libraries** → `+` →
      Nickname `Seeed_Studio_XIAO_Series`, Pfad `${KIPRJMOD}/../../libs/Seeed_Studio_XIAO_Series.kicad_sym`.
   3. *Preferences → Manage Footprint Libraries* → Tab **Project Specific Libraries** → `+` →
      Nickname **genau** `Seeed_Studio_XIAO_Series`, Pfad `${KIPRJMOD}/../../libs/Seeed_Studio_XIAO_Series.pretty`.
      Der Nickname muss so heißen, weil das Symbol seinen Footprint als `Seeed_Studio_XIAO_Series:XIAO-MG24-SMD` sucht.
   4. Im Schaltplan das Symbol **`XIAO-MG24-SMD`** nehmen. Der Footprint hat 32 Pads (14 Randpads + Pads auf der Unterseite).
   - 3D-Modell: Der Footprint verweist auf ein Modell, das nicht im ZIP ist. Im 3D-Viewer fehlt der XIAO dann einfach;
     für Gerber und Bestellung spielt das keine Rolle.
   - `${KIPRJMOD}` ist der Ordner der `.kicad_pro`; `../../libs` zeigt von dort auf `hardware/libs/`. Als **Project**-Bibliothek
     landen die Einträge in `sym-lib-table`/`fp-lib-table` im Projektordner: diese beiden Dateien mit committen, dann
     funktioniert das Projekt auf jedem Rechner (und für meine Prüfung).
   - Die Datei `~PCB-Design.kicad_pro.lck` ist nur eine Sperrdatei, solange KiCad offen ist; sie gehört nicht ins Repo.

## 3. Schaltplan-Struktur: drei Blätter

Wir nutzen **hierarchische Blätter** (Sheets), eins pro Platine:

```
Root
├── anchor.kicad_sch        (Anker-Platine, 1×)
├── distribution.kicad_sch  (Verteiler-Platine, 1×, nur Stecker)
└── led.kicad_sch           (LED-Platine, 1×)
```

- Im Root-Blatt: *Place → Hierarchical Sheet* (Taste `S`), Rechteck ziehen, Dateiname angeben.

**Wichtig – die Platinen sind elektrisch getrennt.** Verbunden werden sie später nur durch Kabel.
Darum:
- Keine Netze zwischen den Blättern verbinden (keine hierarchischen Pins zwischen Anker und Verteiler).
- Die normalen Power-Symbole (`GND`, `+3V3`) sind in KiCad **global** – würdest du sie auf allen Blättern benutzen,
  zieht KiCad Ratsnest-Linien quer über das Panel. Nutze auf jedem Blatt **lokale Power-Symbole**
  (neu in KiCad 10) oder **lokale Net-Labels** (`L`), z. B. `GND_A`, `3V3_A` (Anker), `GND_D` … (Verteiler), `GND_L` … (LED-Platine).
- Den Stecker zeichnest du auf **jeder** Platine einzeln (z. B. J1 auf dem Anker, J2 auf dem Verteiler).

## 4. Bauteile platzieren (`A` = Add Symbol)

Jedes Symbol bekommt diese Felder (Doppelklick → *Fields*):
- `Footprint` (siehe Tabellen unten),
- optional `MPN` (Herstellerteilenummer aus der BOM), damit deine KiCad-BOM gleich die Bestellliste ist.
- **Keine** `LCSC Part #`-Felder mehr: JLCPCB bestückt nichts, du lädst nur Gerber hoch.

> **Stand 13.12.2026:** kein Mux mehr – die 7 Sensoren gehen direkt auf ADC-Pins des XIAO (1 Handgelenk, 4 Finger, 2 Daumen).
> Die LEDs sitzen auf einer eigenen kleinen LED-Platine (1× grün, 1× rot).

### 4.1 Anker-Platine (anchor.kicad_sch)

| Ref | Symbol (KiCad-Lib)                                                                               | Wert                                     | Footprint                                                                                        | Woher                                   |
| --- | ------------------------------------------------------------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------- |
| U1  | Seeed-Lib: XIAO (SMD)                                                                            | XIAO MG24 Sense                          | Seeed XIAO SMD-Footprint, passend zum MG24 (oder ohne Bottom-Pads, Akku dann direkt an den XIAO) | selbst löten                            |
| Q1  | `Transistor_FET:DMG2301L` (falls nicht vorhanden: `Transistor_FET:AO3401A`, gleiche Pinbelegung) | DMG2301L-7                               | `Package_TO_SOT_SMD:SOT-23`                                                                      | DigiKey/Mouser                          |
| JP1 | `Jumper:SolderJumper_2_Open`                                                                     | Brücke Source–Drain von Q1               | `Jumper:SolderJumper-2_P1.3mm_Open_RoundedPad1.0x1.5mm`                                          | Footprint, nicht bestückt               |
| R1  | `Device:R`                                                                                       | 10 kΩ (Gate-Pull-up)                     | `Resistor_SMD:R_0603_1608Metric` (Bauform deines Sample-Books!)                                  | Sample-Book                             |
| R2  | `Device:R`                                                                                       | 100 Ω (Gate-Serienwiderstand, optional)  | R_0603                                                                                           | Sample-Book                             |
| C1  | `Device:C`                                                                                       | 10 µF (3V3 bulk)                         | `Capacitor_SMD:C_0603_1608Metric`                                                                | DigiKey/Mouser (KEMET C0603C106M9PACTU) |
| C2  | `Device:C`                                                                                       | 100 nF (3V3)                             | C_0603                                                                                           | DigiKey/Mouser (KEMET C0603C104K5RACTU) |
| J1  | `Connector_Generic:Conn_01x05`                                                                   | Verteiler-Kabel A: GND, 3V3_SENS, OUT1–3 | `Connector_JST:JST_XH_S5B-XH-A_1x05_P2.50mm_Horizontal` (oder `B5B-XH-A…Vertical`)               | selbst löten                            |
| J4  | `Connector_Generic:Conn_01x04`                                                                   | Verteiler-Kabel B: OUT4–7                | `Connector_JST:JST_XH_S4B-XH-A_1x04_P2.50mm_Horizontal`                                          | selbst löten                            |
| SW1 | `Switch:SW_Push`                                                                                 | Teach-in-Knopf (optional)                | z. B. `Button_Switch_THT:SW_PUSH_6mm` (oder nur 2 Lötpads)                                       | selbst löten                            |
| J2  | `Connector_Generic:Conn_01x03`                                                                   | LED-Platine                              | `Connector_JST:JST_XH_S3B-XH-A_1x03_P2.50mm_Horizontal`                                          | selbst löten                            |
| J3  | `Connector_Generic:Conn_01x02`                                                                   | Akku                                     | passend zum Akku-Stecker (z. B. JST PH 2-pol.), Polarität am Akku nachmessen                     | selbst löten                            |

Verdrahtung Anker:
- XIAO `3V3` → C1, C2 → **Source** von Q1. Q1 **Drain** → Netz `3V3_SENS` → J1 Pin 2.
- JP1 parallel zu Q1 (Source ↔ Drain). Offen = Sensoren werden über Q1 geschaltet. Zugelötet = Sensoren immer an
  (dann Q1 nicht nötig, der Gate-Pin ist frei).
- Q1 **Gate** → R2 → GPIO `SENS_EN`. R1 (10 k) von Gate nach `3V3` → Sensoren sind **aus**, solange der GPIO nicht LOW zieht.
  (P-MOSFET: GPIO LOW = Sensoren an, GPIO HIGH = aus.)
- J1: Pin 1 = `GND`, Pin 2 = `3V3_SENS`, Pins 3–5 = `OUT1`–`OUT3`. J4: Pins 1–4 = `OUT4`–`OUT7`.
  Jeder OUT → ein ADC-Pin des XIAO, **ohne** Kondensator dazwischen.
  5-polig + 4-polig absichtlich, damit man die Stecker nicht vertauschen kann (sonst könnte `3V3_SENS` auf GND landen).
- SW1 zwischen GPIO `BUTTON` und GND (in der Firmware `INPUT_PULLUP`, kein externer Widerstand nötig).
- J2: Pin 1 `LED_G` (GPIO), Pin 2 `LED_R` (GPIO), Pin 3 `GND`.
- Akku J3 → `BAT+`/`BAT−` des XIAO (BAT− ist die Seite zum USB-Port).

Pin-Vorschlag (frei änderbar): D0–D3 = OUT1–OUT4, D7–D9 = OUT5–OUT7,
D4 = LED_G, D5 = LED_R, D6 = SENS_EN, **D10 = BUTTON** (Teach-in-Knopf, frei geworden durch 7 statt 8 Sensoren).

### 4.2 Verteiler-Platine (distribution.kicad_sch) – nur Stecker

| Ref | Symbol | Wert | Footprint | Woher |
|-----|--------|------|-----------|------------|
| J1 | `Conn_01x05` | vom Anker (GND, 3V3_SENS, OUT1–3) | `JST_XH_S5B-XH-A…Horizontal` | selbst löten |
| J9 | `Conn_01x04` | vom Anker (OUT4–7) | `JST_XH_S4B-XH-A…Horizontal` | selbst löten |
| J2–J8 | `Conn_01x03` | zu den 7 Sensoren | `Connector_JST:JST_XH_S3B-XH-A_1x03_P2.50mm_Horizontal` | selbst löten |
| C1 | `Device:C` | 10 µF (3V3_SENS bulk, optional) | C_0603 | DigiKey/Mouser (KEMET C0603C106M9PACTU) |

Verdrahtung: `3V3_SENS` (J1 Pin 2) und `GND` (J1 Pin 1) an alle J2–J8 (dort Pin 1 = 3V3_SENS, Pin 2 = GND, Pin 3 = OUT).
OUT1–OUT3 von J1 Pins 3–5, OUT4–OUT7 von J9 Pins 1–4 → jeweils Pin 3 von J2 … J8.
`3V3_SENS` und `GND` als etwas breitere Bahnen (0,4–0,5 mm) sternförmig oder als Fläche verteilen.

### 4.3 Hall-Sensoren (frei verdrahtet, **nicht** auf der Platine)

Die Sensoren kommen nicht in den Schaltplan; auf der Platine endet ihr Weg an den 3-poligen Steckern J2–J8 des Verteilers.
Pro Sensor ein 3-adriges Kabel (flexible Silikonlitze, 28–30 AWG) vom XH-Stecker zum Sensor im Housing.

| Teil | Wert | Woher |
|------|------|-------|
| DRV5055A3QLPG | TO-92, Hall-Sensor | DigiKey/Mouser |
| Kondensator | 100 nF THT, TDK FG18X7R1H104KNT06 | DigiKey/Mouser |

**So lötest du einen Sensor:**
- TO-92-Pinbelegung: **Pin 1 = VCC, Pin 2 = GND, Pin 3 = OUT** (TI-Datenblatt, Tabelle 4-1; Blick auf die flache, beschriftete Seite, Beinchen nach unten, Pin 1 links).
- 100 nF zwischen **Pin 1 (VCC) und Pin 2 (GND)**, so kurz wie möglich direkt an den Beinchen (mindestens 10 nF).
- **Kein** Kondensator am Ausgang (Pin 3) – das Datenblatt warnt davor ohne Widerstand dazwischen. OUT geht direkt über das Kabel zum ADC-Pin.
- Jede Lötstelle mit Schrumpfschlauch isolieren (die Beinchen liegen eng beieinander, VCC/GND/OUT dürfen sich nicht berühren),
  am besten noch ein Stück Schrumpfschlauch über das ganze Paket als Zugentlastung.
- Kabel am Verteiler-Ende: XH-Crimp, Belegung wie J2–J8: **Pin 1 = 3V3_SENS (→ Sensor Pin 1), Pin 2 = GND (→ Pin 2), Pin 3 = OUT (→ Pin 3)**.
  Pin 1 des Steckers vor dem Crimpen markieren und jeden Sensor nach dem Löten mit dem Multimeter durchmessen (kein Kurzschluss VCC–GND).
- Die Messrichtung ist senkrecht zur flachen, beschrifteten Seite des TO-92. Im Housing so ausrichten, dass diese Seite zum Magneten zeigt.
- Kein Pull-up/Pull-down nötig, der Ausgang ist analog (bei 0 mT ≈ VCC/2 = 1,65 V).
- Gepulst: nach dem Einschalten von `3V3_SENS` die Einschaltzeit t_ON abwarten (Datenblatt, Abschnitt 6.3.7);
  in der Firmware einfach ~1 ms warten, dann alle 7 ADC-Pins lesen.

### 4.4 LED-Platine (led.kicad_sch)

| Ref | Symbol | Wert | Footprint | Woher |
|-----|--------|------|-----------|------------|
| D1 | `Device:LED` | grün LTST-C171KGKT | `LED_SMD:LED_0805_2012Metric` | DigiKey/Mouser |
| D2 | `Device:LED` | rot LTST-C191KRKT | `LED_SMD:LED_0603_1608Metric` | DigiKey/Mouser |
| R1 | `Device:R` | 150 Ω (grün) | R_0603 | Sample-Book |
| R2 | `Device:R` | 330 Ω (rot) | R_0603 | Sample-Book |
| J1, J2 | `Conn_01x03` | Anschluss links / rechts | `JST_XH_S3B-XH-A…` oder 3 Lötlöcher | selbst löten (nur einer genutzt) |

Verdrahtung: J1 und J2 parallel (gleiche Netze): Pin 1 `LED_G` → R1 → D1 (Anode) → D1 (Kathode) → GND;
Pin 2 `LED_R` → R2 → D2 → GND; Pin 3 `GND`. Die beiden Stecker liegen an gegenüberliegenden Kanten,
damit die Platine an beiden Händen passt.

### 4.5 Zusammenfassung: wer welche Begleitteile braucht

| Teil | Begleitbauteile | Woher |
|------|-----------------|-------|
| **DRV5055A3** (je Sensor, frei verdrahtet) | 1× 100 nF THT zwischen Pin 1 und 2, direkt an den Beinchen; nichts am Ausgang | TDK FG18X7R1H104KNT06 (DigiKey) |
| DMG2301L-7 (Sensor-Schalter) | 10 kΩ Gate→3V3 (Pull-up = aus), optional 100 Ω Gate-Serienwiderstand, JP1 parallel | Widerstände: Sample-Book |
| LEDs | grün 150 Ω, rot 330 Ω | Sample-Book |
| XIAO | 10 µF + 100 nF auf 3V3 | KEMET-Kondensatoren (DigiKey/Mouser) |

**Handlöten von SMD:** 0603 geht mit feiner Spitze, Flussmittel und Pinzette gut (erst ein Pad verzinnen, Bauteil
ansetzen, dann das zweite Pad). Gib den SMD-Pads etwas Luft: mindestens ~1 mm Abstand zu Nachbarteilen, damit Spitze
und Pinzette hinkommen. Bei Hotplate: Lötpaste per Zahnstocher oder Spritze, ohne Schablone reicht das für die paar Teile.
**LED-Polarität:** Die Kathode ist auf der Unterseite der Lite-On-LEDs markiert (Datenblatt-Zeichnung); auf dem
Silkscreen die Kathodenseite deutlich markieren.

## 5. Schaltplan prüfen

1. *Tools → Annotate Schematic* – vergibt die Referenzen (R1, C1, …).
2. *Inspect → Electrical Rules Checker (ERC)* – Fehler beheben. Typisch: "Power input not driven" → ein
   `PWR_FLAG`-Symbol an `3V3`/`GND` jeder Platine setzen.
3. *Tools → Assign Footprints* – kontrollieren, dass jedes Symbol einen Footprint hat.

## 6. Layout (PCB Editor)

1. *Tools → Update PCB from Schematic* (`F8`). Alle Footprints landen auf einem Haufen.
2. **Board Setup** (*File → Board Setup*): 2 Lagen, 1,6 mm (oder 1,0 mm für weniger Gewicht).
   JLCPCB-Regeln eintragen: min. Leiterbahn 0,15 mm, Abstand 0,15 mm, Via 0,3 mm Bohrung / 0,6 mm Ring.
   Für dich als Anfänger gemütlicher: 0,25 mm Bahnen, 0,2 mm Abstand.
3. **Umriss und Schnittlinien** (Entscheidung: eine durchgehende Platine, selbst mit dem Dremel trennen, siehe Abschnitt 8):
   - Auf `Edge.Cuts` **nur ein** Rechteck **90 × 90 mm** zeichnen (Kurs-Limit; nicht größer, lieber 89,5 mm wegen Fertigungstoleranz, falls das Limit streng ist). Keine weiteren Linien, Schlitze oder Bohrreihen auf `Edge.Cuts`!
   - Die Teilplatinen als Rechtecke auf `F.Silkscreen` **und** `User.Drawings` zeichnen (= Schnittlinien):
     - Anker ca. 30 × 25 mm (XIAO mittig, Stecker J1 auf der Mittelachse, Antennenbereich des XIAO frei von Kupfer).
     - Verteiler ca. 40 × 30 mm (5-poliger + 4-poliger XH, ca. 15 + 12 mm breit).
     - LED-Platine ca. 15 × 10 mm (Stecker an zwei gegenüberliegenden Kanten).
   - Vorschlag für die Aufteilung auf 90 × 90 mm (Maße in mm, Ursprung oben links, 3 mm Gassen):
     ```
     y 0–30   | Verteiler 40×30 (x 0–40) | Anker 30×25 (x 43–73) | LED 10×15 hochkant (x 76–86)
     y 33–40  | Name, Matrikelnummer, JLCJLCJLCJLC
     y 40–90  | frei
     ```
     Die drei Platinen brauchen nur ein Drittel der Fläche. Du kannst sie also auch großzügiger anlegen (mehr Platz zum
     Löten, Befestigungslöcher für das Housing).
     Zum Außenrand brauchst du keine Gasse, nur ≥ 1 mm Abstand für Kupfer.
   - Zwischen zwei Teilplatinen **3 mm Abstand** lassen (Schnittgasse). Der Dremel-Trennscheibe frisst ca. 1 mm, der Rest ist Reserve zum Schleifen.
   - In jede Schnittgasse eine **Rule Area (Keepout)** auf allen Kupferlagen legen (*Place → Rule Area*, Haken bei
     "Keep out tracks / vias / pads / copper pours"). Dann gibt es dort garantiert kein Kupfer und der DRC meckert, wenn eine Bahn reinläuft.
   - **Abstände zur späteren Kante** (also zum Rand der Schnittgasse): Leiterbahnen und Kupferflächen ≥ 1 mm,
     SMD-Bauteile ≥ 2 mm (Keramikkondensatoren reißen sonst durch die Vibration beim Schneiden), Stecker/Lötlöcher ≥ 1,5 mm.
     Am einfachsten: das Keepout jeweils 1 mm breiter als die Gasse machen (also 5 mm breit, mittig auf der Gasse).
   - Die JLCPCB-Auftragsnummer landet sonst irgendwo auf dem Silkscreen. Den Text `JLCJLCJLCJLC` an eine Stelle
     im Abfall setzen, dann druckt JLCPCB die Nummer genau dort (Option "Specify a location" beim Bestellen).
4. Footprints in die jeweiligen Umrisse schieben (`M` = Move, `R` = Rotate). Die Ratsnest-Linien zeigen dir, was zusammengehört.
5. **Leiterbahnen** ziehen (`X`). Signale 0,25 mm, `3V3`/`GND` 0,4–0,5 mm.
6. **GND-Fläche**: *Add Filled Zone* auf `B.Cu`, Netz `GND_x` – pro Teilplatine eine eigene Zone, nur innerhalb ihrer Schnittlinie (die Keepouts schützen die Gassen zusätzlich).
   `B` drückt alle Zonen neu.
7. **Silkscreen**: Platinenname, Pin-Belegung der Stecker (z. B. "GND 3V3 1 2 3" und "4 5 6 7"), an J2–J8 welcher
   Sensor (z. B. "WR", "I", "M", "R", "P", "T1", "T2"), "L/R"-Hinweis auf dem Verteiler.
8. *Inspect → Design Rules Checker* bis 0 Fehler. *View → 3D Viewer* (`Alt+3`) zum Anschauen.

## 7. Gerber für JLCPCB erzeugen (ohne Bestückung)

1. Im PCB Editor: Fabrication-Toolkit-Button in der Toolbar → erzeugt in `production/` u. a. `gerber.zip`.
   (Ohne Plugin: *File → Fabrication Outputs → Gerbers* + *Drill Files*, dann alles zippen.)
2. Bei JLCPCB nur `gerber.zip` hochladen. **PCB Assembly nicht aktivieren.**
3. Im Online-Gerber-Viewer prüfen: Umriss 90 × 90 mm, alle Bohrungen da, Silkscreen lesbar, Schnittgassen frei.
4. `bom.csv`/`positions.csv` brauchst du nicht; deine Bestellliste ist [bom-draft.md](bom-draft.md).

## 8. Panel: eine Platine bestellen, selbst trennen

**Entscheidung (Laurin, 12.12.2026):** Eine durchgehende Platine (seit 15.12. **90 × 90 mm**, vorher 100 × 100) ohne Mousebites, Bohrreihen oder Schlitze.
Die Teilplatinen werden nur per Silkscreen markiert und zu Hause mit dem Dremel getrennt.

Warum nicht Mousebites oder "viele Bohrungen zum Rausbrechen": JLCPCB zählt jede Platine, die durch V-Cut, Fräsung
**oder Bohrlöcher** abtrennbar ist, als eigenes Design und verlangt Aufpreis (bei uns wären es 3 Designs).
Ein einziger Umriss ohne Trennhilfen zählt als ein Design.
Quelle: [JLCPCB – Different design in your PCB files](https://jlcpcb.com/help/article/different-design-in-your-pcb-files).

### Trennen mit dem Dremel – Sicherheit

FR4 ist Glasfaser + Epoxid. Der Staub enthält feine Glasfasern und reizt Haut, Augen und Lunge.
- **Atemschutz**: mindestens FFP2/P2, besser FFP3/P3. Deine A3P2-Maske passt (der P2-Teil filtert den Staub).
- **Schutzbrille** (Splitter und Staub), lange Ärmel, danach Hände waschen.
- **Staub binden**: Staubsauger direkt an der Schnittstelle (nicht pusten!) oder **nass schneiden** (Platine anfeuchten / unter
  langsam tropfendem Wasser, Dremel nicht ins Wasser halten). Draußen oder bei offenem Fenster arbeiten.
- Platine fest einspannen (Schraubstock mit Schutzbacken oder Zwingen auf einem Brett), niemals in der Hand halten.
- **Werkzeug**: Diamant-Trennscheibe oder glasfaserverstärkte Trennscheibe, mittlere Drehzahl, wenig Druck,
  in der Mitte der Schnittgasse schneiden.
- Kanten danach mit Schleifpapier (nass, ~240er) glätten. Arbeitsplatz feucht abwischen statt kehren.
- Erst **trennen und Staub abwaschen**, dann löten: zuerst die SMD-Teile (MOSFET, 0603, LEDs), danach die THT-Teile
  (Stecker, XIAO). Die Sensoren mit ihren Kondensatoren werden separat frei verdrahtet (Abschnitt 4.3). Alle Bauteile bleiben ≥ 2 mm von der Schnittkante weg.

## 9. Checkliste vor dem Hochladen

- [ ] Name und Matrikelnummer auf PCB
- [ ] ERC und DRC ohne Fehler
- [ ] **XIAO-Antenne**: kein Kupfer (keine GND-Fläche, keine Bahnen) unter und neben dem Antennenende des MG24 (gegenüber USB) – Keepout auf allen Lagen
- [ ] **XIAO-Footprint** passt genau zum MG24 (Bottom-Pads!) – oder Bottom-Pads weglassen und Akku direkt an BAT+/BAT− des XIAO löten
- [ ] **Akku-Polarität** am echten Akku nachgemessen, bevor der Akku-Stecker festgelegt wird (JST-PH-Akkus sind je nach Hersteller vertauscht)
- [ ] **Sensor-Stecker J2–J8**: Pin 1 = 3V3_SENS, Pin 2 = GND, Pin 3 = OUT (passt zur TO-92-Pinbelegung 1 VCC, 2 GND, 3 OUT der frei verdrahteten Sensoren)
- [ ] **Stecker Pin 1** überall gleich (Anker ↔ Verteiler ↔ Sensorkabel), inkl. Crimp-Richtung der Kabel; Belegung auf dem Silkscreen
- [ ] **LEDs**: Vorwiderstände so platziert, dass sie sich von Hand tauschen lassen (Helligkeit anpassen); Footprint-Bauform passt zum Sample-Book (0603 oder 0805?)
- [ ] **Polarität im Silkscreen**: Kathode beider LEDs und Pin 1 des MOSFETs deutlich markiert (du lötest selbst)
- [ ] Alle 7 OUT-Leitungen landen auf ADC-fähigen Pins; kein Kondensator direkt am Sensorausgang
- [ ] JP1 (Brücke über den MOSFET) vorhanden
- [ ] P-MOSFET richtig herum (Source an 3V3, Drain an 3V3_SENS), Gate-Pull-up nach 3V3
- [ ] MOSFET-Pinbelegung DMG2301L im Datenblatt geprüft (SOT-23: 1 = G, 2 = S, 3 = D) und mit dem Symbol verglichen
- [ ] XIAO-Bottom-Pads (BAT±) im Footprint vorhanden
- [ ] Stecker-Belegung Anker J1/J4 ↔ Verteiler J1/J9 und Anker J2 ↔ LED-Platine identisch (Pin 1 = Pin 1!)
- [ ] Silkscreen: Pinbelegung an allen Steckern, Sensorname an J2–J8
- [ ] Bei JLCPCB nur Gerber hochgeladen, **PCB Assembly aus**
- [ ] `Edge.Cuts` enthält nur das 90 × 90 mm Rechteck; Schnittgassen 3 mm mit Kupfer-Keepout, Bauteile ≥ 2 mm von der Gasse
