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

> **Stand 15.12.2026:** Alle drei Blätter sind gezeichnet. `anchor.kicad_sch` ist von dir (Laurin),
> `distribution.kicad_sch` und `led.kicad_sch` hat Claude passend zu deinen Steckerbelegungen erstellt (ERC mit KiCad 10.0.9: 0 Fehler).
> Als Nächstes: PCB.

Wir nutzen **hierarchische Blätter** (Sheets), eins pro Platine:

```
Root (PCB-Design.kicad_sch)
├── anchor.kicad_sch        (Anker-/Mount-Platine am Handgelenk)
├── distribution.kicad_sch  (Verteiler-Platine auf dem Handrücken, nur Stecker + 1 Kondensator)
└── led.kicad_sch           (LED-Platine neben der Anker-Platine)
```

**Wichtig – die Platinen sind elektrisch getrennt.** Verbunden werden sie später nur durch Kabel.
Darum:
- Keine Netze zwischen den Blättern verbinden (keine hierarchischen Pins, keine globalen Labels).
- Die normalen Power-Symbole (`GND`, `+3.3V`) sind **global**. Würdest du sie auf mehreren Blättern mit demselben Namen
  benutzen, zieht KiCad Ratsnest-Linien quer über die Schnittgassen. So ist es gelöst:
  - **Anker:** Power-Symbole mit umbenanntem Wert `GND1` und `+3.3V1` (nur auf diesem Blatt), plus `PWR_FLAG`.
  - **Verteiler:** nur lokale Labels `GND_D`, `3V3_SENS_D` (keine Power-Symbole).
  - **LED-Platine:** nur lokale Labels `GND_L`, `LED_G`, `LED_R`.
  - Lokale Labels gelten nur auf ihrem Blatt, also gibt es keine Verbindung über Kupfer zwischen den Platinen.
- **Referenzen:** Anker ohne Präfix (R1, C1, Q1 …), Verteiler 2xx (J201 …), LED-Platine 3xx (J301, R301 …).
  So gibt es keine doppelten Referenzen im gemeinsamen PCB.
- **Stecker-Namen „L2RfF“** (left to right from front): Der Name zählt die Signale so auf, wie man sie von vorn auf den
  liegenden XH-Stecker sieht, also von Pin n bis Pin 1. Beispiel `L2RfF_3V3_GND_D1_D2_D3`: Pin 5 = 3V3_SENS, Pin 4 = GND,
  Pin 3 = D1, Pin 2 = D2, Pin 1 = D3.
- **Kabel 1:1:** Pin n am Anker = Pin n am Verteiler bzw. an der LED-Platine. Dieselbe Steckerbauform an beiden Enden,
  die Crimp-Kontakte jeweils in dieselbe Position.

## 4. Bauteile (Stand der Schaltpläne)

Jedes Symbol hat `Footprint`; optional `MPN` (Herstellerteilenummer aus der BOM). Keine `LCSC Part #`-Felder:
JLCPCB bestückt nichts, du lädst nur Gerber hoch.

### 4.1 Anker-/Mount-Platine (anchor.kicad_sch, von Laurin)

| Ref | Symbol | Wert | Footprint | Woher |
|-----|--------|------|-----------|-------|
| U1 | `Seeed_Studio_XIAO_Series:XIAO-MG24-SMD` | XIAO MG24 Sense | `Seeed_Studio_XIAO_Series:XIAO-MG24-DIP` (XIAO auf Stiftleisten) | vorhanden |
| Q1 | `Transistor_FET:Q_PMOS_GSD` (Pin 1 G, 2 S, 3 D = DMG2301L) | DMG2301L-7 | `Package_TO_SOT_SMD:SOT-23` | DigiKey/Mouser |
| JP1 | `Jumper:SolderJumper_2_Open` | Brücke Source–Drain von Q1 | `Jumper:SolderJumper-2_P1.3mm_Open_RoundedPad1.0x1.5mm` | nur Pads |
| R1 | `Device:R` | 10k (Gate-Pull-up) | `Resistor_SMD:R_0603_1608Metric` | Sample-Book |
| R2 | `Device:R` | 100R (Gate-Serienwiderstand) | R_0603 | Sample-Book |
| R3 | `Device:R` | 10k (Pull-down am Knopf) | R_0603 | Sample-Book |
| C1 | `Device:C` | 10u (3V3) | `Capacitor_SMD:C_0603_1608Metric` | DigiKey/Mouser |
| C2 | `Device:C` | 100n (3V3) | C_0603 | DigiKey/Mouser |
| SW1 | `Switch:SW_Push` | Teach-in-Knopf | `Button_Switch_THT:SW_PUSH_6mm` | 6×6-mm-THT-Taster |
| `L2RfF_3V3_GND1_D1_D2_D3` | `Conn_01x05` | zum Verteiler | `Connector_JST:JST_XH_S5B-XH-A_1x05_P2.50mm_Horizontal` | vorhanden |
| `L2RfF_D4_D5_D6_D7` | `Conn_01x04` | zum Verteiler | `Connector_JST:JST_XH_S4B-XH-A_1x04_P2.50mm_Horizontal` | vorhanden |
| `L2RfF_D9_D10_GND1` | `Conn_01x03` | zur LED-Platine | `Connector_JST:JST_XH_S3B-XH-A_1x03_P2.50mm_Horizontal` | vorhanden |

**Pinbelegung XIAO (Laurins Schaltplan):**

| Pin | Funktion | Netz |
|-----|----------|------|
| D0 | Sensor-Versorgung schalten (über R2 an das Gate von Q1; LOW = Sensoren an, HIGH = aus) | SENS_EN |
| D1–D7 | Sensor-Ausgänge (ADC) | OUT1–OUT7 |
| D8 | Teach-in-Knopf: SW1 nach 3V3, R3 10k nach GND → **gedrückt = HIGH** (`INPUT`, kein `INPUT_PULLUP`) | BUTTON |
| D9 | grüne LED (aktiv HIGH) | LED_G |
| D10 | rote LED (aktiv HIGH) | LED_R |
| 3V3 | C1, C2, Source von Q1, R1, JP1, SW1 | +3.3V1 |
| BAT | **frei**: Akku wird direkt an die BAT-Pads unter dem XIAO gelötet (geht, weil der XIAO auf Stiftleisten sitzt) | – |

**Stecker zum Verteiler** (Pin n = Pin n am Verteiler):
- 5-polig `L2RfF_3V3_GND1_D1_D2_D3`: Pin 1 OUT3 (D3), 2 OUT2 (D2), 3 OUT1 (D1), 4 GND, 5 3V3_SENS (Drain von Q1)
- 4-polig `L2RfF_D4_D5_D6_D7`: Pin 1 OUT7 (D7), 2 OUT6 (D6), 3 OUT5 (D5), 4 OUT4 (D4)
- 5-polig + 4-polig absichtlich, damit man die Stecker nicht vertauschen kann.

**Stecker zur LED-Platine** `L2RfF_D9_D10_GND1`: Pin 1 GND, 2 LED_R (D10), 3 LED_G (D9).

JP1 parallel zu Q1: offen = Sensoren über Q1 gepulst, zugelötet = Sensoren immer an.
Kein Kondensator an den Sensor-Ausgängen.

### 4.2 Verteiler-Platine (distribution.kicad_sch) – passiv

| Ref | Symbol | Wert | Footprint | Woher |
|-----|--------|------|-----------|-------|
| J201 | `Conn_01x05` | `L2RfF_3V3_GND_D1_D2_D3` (vom Anker) | `Connector_JST:JST_XH_S5B-XH-A_1x05_P2.50mm_Horizontal` | vorhanden |
| J202 | `Conn_01x04` | `L2RfF_D4_D5_D6_D7` (vom Anker) | `Connector_JST:JST_XH_S4B-XH-A_1x04_P2.50mm_Horizontal` | vorhanden |
| J203–J209 | `Conn_01x03` | `S1_D1` … `S7_D7`, je `L2RfF_OUT_GND_3V3` (zu den Sensoren) | `Connector_JST:JST_XH_S3B-XH-A_1x03_P2.50mm_Horizontal` | vorhanden |
| C201 | `Device:C` | 10u (3V3_SENS, Puffer) | `Capacitor_SMD:C_0603_1608Metric` | DigiKey/Mouser |

Belegung:
- J201: Pin 1 OUT3, 2 OUT2, 3 OUT1, 4 `GND_D`, 5 `3V3_SENS_D` (wie am Anker).
- J202: Pin 1 OUT7, 2 OUT6, 3 OUT5, 4 OUT4 (wie am Anker).
- J203 … J209 (Sensor S1 … S7 an D1 … D7): Pin 1 `3V3_SENS_D`, Pin 2 `GND_D`, Pin 3 `OUTn`.
  Das passt zum TO-92 des DRV5055 (Pin 1 VCC, 2 GND, 3 OUT), das Sensorkabel ist also 1:1.
- Welcher Sensor (Handgelenk, Finger, Daumen) an welchem Stecker hängt, legst du beim Verkabeln fest und schreibst es
  auf den Silkscreen. Die Firmware ordnet es zu.
- `3V3_SENS_D` und `GND_D` als breitere Bahnen (0,4–0,5 mm) oder Fläche verteilen.

### 4.3 Hall-Sensoren (frei verdrahtet, **nicht** auf der Platine)

Die Sensoren kommen nicht in den Schaltplan; auf der Platine endet ihr Weg an den 3-poligen Steckern J203–J209 des Verteilers.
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
- Kabel am Verteiler-Ende: XH-Crimp, Belegung wie J203–J209: **Pin 1 = 3V3_SENS (→ Sensor Pin 1), Pin 2 = GND (→ Pin 2), Pin 3 = OUT (→ Pin 3)**.
  Pin 1 des Steckers vor dem Crimpen markieren und jeden Sensor nach dem Löten mit dem Multimeter durchmessen (kein Kurzschluss VCC–GND).
- Die Messrichtung ist senkrecht zur flachen, beschrifteten Seite des TO-92. Im Housing so ausrichten, dass diese Seite zum Magneten zeigt.
- Kein Pull-up/Pull-down nötig, der Ausgang ist analog (bei 0 mT ≈ VCC/2 = 1,65 V).
- Gepulst: nach dem Einschalten von `3V3_SENS` die Einschaltzeit t_ON abwarten (Datenblatt, Abschnitt 6.3.7);
  in der Firmware einfach ~1 ms warten, dann alle 7 ADC-Pins lesen.

### 4.4 LED-Platine (led.kicad_sch)

| Ref | Symbol | Wert | Footprint | Woher |
|-----|--------|------|-----------|-------|
| D301 | `Device:LED` | grün LTST-C171KGKT | `LED_SMD:LED_0805_2012Metric` | DigiKey/Mouser |
| D302 | `Device:LED` | rot LTST-C191KRKT | `LED_SMD:LED_0603_1608Metric` | DigiKey/Mouser |
| R301 | `Device:R` | 150 (grün, ca. 8 mA) | `Resistor_SMD:R_0603_1608Metric` | Sample-Book |
| R302 | `Device:R` | 330 (rot, ca. 4 mA) | R_0603 | Sample-Book |
| J301, J302 | `Conn_01x03` | `L2RfF_D9_D10_GND` | `Connector_JST:JST_XH_S3B-XH-A_1x03_P2.50mm_Horizontal` | vorhanden (nur einer bestückt) |

Verdrahtung: J301 und J302 parallel, Pin 1 `GND_L`, Pin 2 `LED_R` (D10), Pin 3 `LED_G` (D9), also Pin n = Pin n am Anker.
`LED_G` → R301 → Anode D301, Kathode → `GND_L`; `LED_R` → R302 → Anode D302, Kathode → `GND_L`.
Die beiden Stecker kommen im Layout an gegenüberliegende Kanten, damit die Platine an beiden Händen passt.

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
     - Anker ca. 30 × 25 mm (XIAO mittig, 5-poliger Stecker auf der Mittelachse, Antennenbereich des XIAO frei von Kupfer).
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
7. **Silkscreen**: Platinenname, Pin-Belegung der Stecker (z. B. "GND 3V3 1 2 3" und "4 5 6 7"), an J203–J209 welcher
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
- [ ] **Sensor-Stecker J203–J209**: Pin 1 = 3V3_SENS, Pin 2 = GND, Pin 3 = OUT (passt zur TO-92-Pinbelegung 1 VCC, 2 GND, 3 OUT der frei verdrahteten Sensoren)
- [ ] **Stecker Pin 1** überall gleich (Anker ↔ Verteiler ↔ Sensorkabel), inkl. Crimp-Richtung der Kabel; Belegung auf dem Silkscreen
- [ ] **LEDs**: Vorwiderstände so platziert, dass sie sich von Hand tauschen lassen (Helligkeit anpassen); Footprint-Bauform passt zum Sample-Book (0603 oder 0805?)
- [ ] **Polarität im Silkscreen**: Kathode beider LEDs und Pin 1 des MOSFETs deutlich markiert (du lötest selbst)
- [ ] Alle 7 OUT-Leitungen landen auf ADC-fähigen Pins; kein Kondensator direkt am Sensorausgang
- [ ] JP1 (Brücke über den MOSFET) vorhanden
- [ ] P-MOSFET richtig herum (Source an 3V3, Drain an 3V3_SENS), Gate-Pull-up nach 3V3
- [ ] MOSFET-Pinbelegung DMG2301L im Datenblatt geprüft (SOT-23: 1 = G, 2 = S, 3 = D) und mit dem Symbol verglichen
- [ ] XIAO-Bottom-Pads (BAT±) im Footprint vorhanden
- [ ] Stecker-Belegung Anker 5-pol/4-pol ↔ Verteiler J201/J202 und Anker 3-pol ↔ LED-Platine J301/J302 identisch (Pin 1 = Pin 1!)
- [ ] Silkscreen: Pinbelegung an allen Steckern, Sensorname an J203–J209
- [ ] Bei JLCPCB nur Gerber hochgeladen, **PCB Assembly aus**
- [ ] `Edge.Cuts` enthält nur das 90 × 90 mm Rechteck; Schnittgassen 3 mm mit Kupfer-Keepout, Bauteile ≥ 2 mm von der Gasse
