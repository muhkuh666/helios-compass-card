# ☀️ Helios Compass Card

🇬🇧 [English](README.md) · 🇩🇪 **Deutsch**

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
[![Validate](https://github.com/muhkuh666/helios-compass-card/actions/workflows/validate.yml/badge.svg)](https://github.com/muhkuh666/helios-compass-card/actions/workflows/validate.yml)
![Lizenz](https://img.shields.io/github/license/muhkuh666/helios-compass-card)
![Version](https://img.shields.io/badge/version-1.20.0-orange.svg)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-muhkuh666-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/muhkuh666)

**PV-Sonnenkompass für Home Assistant.** Die Karte zeigt, aus welcher Himmelsrichtung deine Solaranlage wie viel liefert. Jeder Sektor der Rose steht für eine Sonnenrichtung. Die Farben zeigen die Leistungsklassen, die Länge den Anteil an Zeit oder Ertrag. Darunter liegt auf Wunsch ein Luftbild deines Hauses.

Geeignet für Balkonkraftwerke, Dachanlagen und beides zusammen.

<p align="center">
  <img src="https://raw.githubusercontent.com/muhkuh666/helios-compass-card/main/images/zeit.png" alt="Ansicht Zeit mit Sonnenbahnen" width="32%">
  <img src="https://raw.githubusercontent.com/muhkuh666/helios-compass-card/main/images/schatten.png" alt="Ansicht Schatten (Verschattungskarte)" width="32%">
  <img src="https://raw.githubusercontent.com/muhkuh666/helios-compass-card/main/images/sommer-winter.png" alt="Sommer mit Winter zum Vergleich" width="32%">
</p>
<p align="center"><sub>Links: Ansicht „Zeit“ über 1 Jahr mit Sonnenbahnen · Mitte: Verschattungskarte · Rechts: Sommer mit Winter gestrichelt zum Vergleich</sub></p>

[![In HACS öffnen](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=muhkuh666&repository=helios-compass-card&category=plugin)

---

## Funktionen

- **Solarrose:** 16-teilige Kompassrose (N, NNO, NO … NNW) mit Sektoren nach Sonnenrichtung, gestapelt nach Leistungsklassen.
- **Sieben Ansichten** per Umschalter:
  - **Flächen:** nur das Hausbild mit deinen markierten Strängen, ohne Balken – mit großer Beschriftung und Summenzeile (erscheint, sobald Flächen markiert sind).
  - **Leistung:** Leistungsverlauf als Punkte und Linie (Winkel = Sonnenrichtung, Abstand = Leistung in W/kW) mit Punkt für die aktuelle Leistung.
  - **Zeit:** Wie lange kam die Sonne aus welcher Richtung?
  - **Ertrag:** Wie viel kWh kamen aus welcher Richtung?
  - **Ø Leistung:** Durchschnittsleistung je Richtung.
  - **Uhr:** Heatmap nach Uhrzeit – Winkel = Uhrzeit, jeder Ring ein Tag (ab 9 Wochen eine Woche), Farbe = Ø Leistung. Zeigt Schatten zur gleichen Uhrzeit, Wettertage und Ausfälle.
  - **Schatten:** Verschattungskarte aus Richtung × Sonnenhöhe. Sie zeigt, bei welchem Sonnenstand Bäume oder Nachbarhäuser Schatten werfen.
- **Sonnenbahnen:** die heutige Bahn mit Uhrzeiten, Auf- und Untergang sowie die Bahnen am längsten (21.6.) und kürzesten Tag (21.12.).
- **Zeiträume:** **Heute** (ab Mitternacht), 1, 8, 12 und 24 Stunden, 7, 14 und 30 Tage, 1 Jahr, außerdem **Sommer** und **Winter** mit der jeweils anderen Jahreszeit als Vergleich.
- **Gemessener Ertrag:** Mit einem Energiezähler (kWh) je Anlage sind Ertrag, kWh/kWp und „Ertrag heute“ exakt gemessen statt berechnet.
- **Ertrag pro kWp:** spezifischer Ertrag je Anlage, z. B. „BKW 1,8 · Dach 1,5 kWh/kWp“ für einen fairen Vergleich.
- **Mehrere Anlagen:** z. B. BKW, Dach und „Gesamt“ (Summe) per Umschalter in einer Karte.
- **Ertrag je Richtung in kWh:** Die Ansicht „Ertrag“ zeigt, wie viele kWh aus welcher Richtung kamen, z. B. für heute. Mit Energiezähler ist die Summe gemessen.
- **Auslastung in %:** je Anlage und gesamt, als Zeile mit Balken und als Eckwert.
- **Kennzahlen:** Ertrag im Zeitraum, Spitzenleistung mit Zeitpunkt und Richtung, beste Richtung.
- **Modulausrichtung:** gestrichelte Pfeile mit Name und Neigung für jedes Modulfeld.
- **Stränge im Bild markieren:** Modulflächen per drehbarem Raster oder frei gezeichnet, live eingefärbt nach Auslastung, mit ☀/☁ und optional je Modul ein eigener Sensor.
- **Hausbild (optional):** drehen, verschieben, skalieren und rund zuschneiden.
- **Live-Werte:** Sonnenmarker als Pfeil, Kreis, Sonnensymbol oder Punkt, am Rand oder auf Sonnenhöhe, Sonnenazimut, Sonnenhöhe und aktuelle Leistung in den Ecken.
- **Legende:** Anteil je Leistungsklasse. Die Klasse, in der die aktuelle Leistung liegt, ist umrandet.
- **Deutsch & Englisch:** Die Sprache folgt automatisch deinem Home-Assistant-Benutzer (`language: auto | de | en`).
- **Grafischer Editor:** Alle Optionen sind per Klick einstellbar, YAML ist optional.
- Tooltips beim Überfahren der Sektoren. Ein Klick auf einen Eckwert öffnet die Detailansicht der Entität.
- Gewählte Anlage, Ansicht und Zeitraum werden je Browser gemerkt.

Den Sonnenstand für den Verlauf berechnet die Karte aus dem Standort deines Home Assistant. Du brauchst nur deinen Leistungssensor.

---


## 🔮 Helios-Oracle-Prognose
Mit der Integration [Helios Oracle](https://github.com/muhkuh666/helios-oracle) zeigt die Karte die heutige PV-Prognose als pink gepunktete Linie in der Ansicht **Leistung** sowie zwei zusätzliche Eckwerte: *Prognose heute* und *Prognose noch*.

```yaml
oracle_entity: sensor.helios_oracle_leistung_jetzt
corners:
  top_right: { type: oracle_today }
  bottom_right: { type: oracle_remaining }
```

<p align="center"><img src="images/oracle.png" width="420" alt="Helios-Oracle-Prognose in der Ansicht Leistung"></p>

## Installation

### Über HACS (empfohlen)

1. Klicke oben auf **„In HACS öffnen“**. Alternativ: **HACS → ⋮ → Benutzerdefinierte Repositories**, URL `https://github.com/muhkuh666/helios-compass-card` eintragen und den Typ **Dashboard** wählen.
2. Suche nach **Helios Compass Card** und wähle **Herunterladen**.
3. Lade den Browser mit **Strg+F5** neu. In der Companion-App setzt du stattdessen den Frontend-Cache zurück.

HACS trägt die Ressource automatisch ein.

### Manuell

1. Kopiere `helios-compass-card.js` nach `/config/www/`.
2. Öffne **Einstellungen → Dashboards → ⋮ → Ressourcen → Ressource hinzufügen**. URL: `/local/helios-compass-card.js`, Typ: **JavaScript-Modul**.
3. Lade den Browser mit **Strg+F5** neu.

---

## Schnellstart

Bearbeite das Dashboard, wähle **Karte hinzufügen** und suche nach **„Helios Compass Card“**. Wähle deinen PV-Sensor, fertig.

Die minimale YAML-Konfiguration:

```yaml
type: custom:helios-compass-card
power_entity: sensor.pv_leistung
max_power: 8000
```

Für ein Balkonkraftwerk:

```yaml
type: custom:helios-compass-card
title: BKW
power_entity: sensor.bkw_leistung
max_power: 800
legend_label: BKW-Leistung
```

---

## Grafischer Editor

Der Editor ist in Abschnitte gegliedert. Die Vorschau aktualisiert sich bei jeder Änderung sofort.

| Abschnitt | Inhalt |
|---|---|
| ⚙️ **Allgemein** | Titel, PV-Sensor, maximale Leistung, Beschriftung der Farbskala, kWp |
| 🧭 **Darstellung** | Standard-Ansicht, Standard-Zeitraum, angezeigte Zeitraum-Buttons, Sommer/Winter-Vergleich, Sonnenbahnen, Anzahl und Deckkraft der Sektoren, Höhenringe der Schatten-Ansicht, Umschalter, Kennzahlen und Farbskala ein/aus |
| 🏠 **Hausbild** | Bildpfad, Drehung, Verschieben, Größe, Deckkraft, runder Zuschnitt |
| 🟩 **Flächen im Bild** | Stränge/Module auf dem Luftbild markieren: Raster mit Drehung, Größe, Pinsel, Radierer und Modul-Sensor, oder frei zeichnen |
| 🔲 **Werte in den Ecken** | je Ecke: Leistung der gewählten Anlage, beliebige Entität (mit Einheit und Nachkommastellen), Sonnenazimut, Sonnenhöhe oder ausblenden |
| 🔆 **Anlagen** | mehrere Sensoren mit kWp, eigenen Modulfeldern und Leistungsklassen, Summe „Gesamt“, Standard-Anlage |
| 📐 **Modulausrichtung** | Modulfelder für alle Anlagen: Name, Farbe, Azimut, Neigung, kWp |
| 🎨 **Leistungsklassen & Farben** | automatisch oder einzeln bearbeitbar, mit Farbwähler |
| 🛠️ **Erweitert** | Sonnen-Entität, Stundenwert für 7/14 Tage, Aktualisierung, Standort, Umrechnungsfaktor |

Listen (Anlagen, Modulfelder, Farbstufen) lassen sich hinzufügen, entfernen und mit ↑ ↓ sortieren. In die YAML schreibt der Editor nur Werte, die vom Standard abweichen.

---

## Die sechs Ansichten

| Ansicht | Darstellung | Legende | Wofür? |
|---|---|---|---|
| **Leistung** | Verlauf als Punkte/Linie, Abstand zur Mitte = Leistung (Ringe in W/kW), großer Punkt = aktuelle Leistung | Zeitanteil je Leistungsklasse | Wann kam aus welcher Richtung wie viel Leistung? |
| **Zeit** | Anteil der Sonnenzeit aus dieser Richtung | Zeitanteil je Leistungsklasse | Wann steht die Sonne wo, und wie viel kommt dabei an? |
| **Ertrag** | kWh aus dieser Richtung (oder Anteil in %, `energy_display`) | Ertragsanteil je Leistungsklasse | Aus welcher Richtung kommt meine Energie, z. B. heute? |
| **Ø Leistung** | Durchschnittsleistung bei Sonne aus dieser Richtung | Zeitanteil je Leistungsklasse | Welche Richtung liefert im Schnitt am meisten? |
| **Uhr** | Winkel = Uhrzeit (0 Uhr oben), Ring = Tag bzw. Woche (innen älter, außen neuer), Farbe = Ø Leistung, orange Linie = jetzt | Zeitanteil je Leistungsklasse | Wann am Tag gibt es Leistung, wann Schatten oder Ausfälle? Am besten mit 7 Tagen bis 1 Jahr. |
| **Schatten** | Raster aus Richtung × Sonnenhöhe (Rand = Horizont, Mitte = Zenit), Farbe = Ø Leistung | Zeitanteil je Leistungsklasse | Bei welchem Sonnenstand gibt es Schatten? |

Gezählt wird nur die Zeit, in der die Sonne über dem Horizont steht.

**Tipp für die Schatten-Ansicht:** Wähle **1 Jahr**, damit möglichst viele Sonnenstände vorkommen. Ein Bereich, der dunkler ist als seine Nachbarn bei gleicher Höhe, deutet auf Verschattung hin. Typisch sind tief stehende Sonne im Winter und Bäume im Südwesten.

---

## Sonnenbahnen

Die Karte zeichnet über die Rose:

- **Heute** (orange): mit Stundenpunkten, Uhrzeiten alle 3 Stunden sowie Auf- ↑ und Untergang ↓ mit Uhrzeit.
- **21.6.** (gelb, gestrichelt): längster Tag, höchste Sonnenbahn.
- **21.12.** (blau, gestrichelt): kürzester Tag, niedrigste Sonnenbahn.
- **Sonne jetzt:** als leuchtender Punkt auf der heutigen Bahn.

Bei den Bahnen gilt: Abstand zur Mitte = Sonnenhöhe (Rand = Horizont, Mitte = Zenit). Zusammen mit dem Hausbild siehst du, welche Dachfläche zu welcher Jahreszeit wann Sonne bekommt. Fährst du über eine Bahn, erscheinen Auf- und Untergang, Richtung und Mittagshöhe.

Mit dem **☀-Knopf** oben rechts blendest du die Bahnen direkt in der Karte ein und aus. Die Wahl wird gemerkt.

```yaml
show_sun_paths: true
sun_path_toggle: true
sun_paths: [today, summer, winter]
```

Die Ansicht **Schatten** (oder jede andere) blendest du über `metrics` aus dem Umschalter aus, im Editor unter 🧭 Darstellung → *Angezeigte Ansichten*:

```yaml
metrics: [time, energy, avg_power]
```

---

## Stränge im Hausbild markieren

Unter **🟩 Flächen im Bild** markierst du jeden Strang und das Balkonkraftwerk direkt auf deinem Luftbild. Die Karte färbt die Flächen dann **live** ein:

- **Farbstärke = Auslastung:** Ein Strang mit 65 % leuchtet kräftig, einer mit 10 % nur blass.
- **☀ / ☁:** Mit Azimut und Neigung der Fläche erkennt die Karte, ob die Sonne die Fläche gerade direkt trifft. Steht sie dahinter, ist der Rand gestrichelt.
- **Beschriftung** mit Name, Leistung und Auslastung (abschaltbar).
- **Antippen** einer Fläche wählt die passende Anlage im Umschalter.

**So markierst du (empfohlen: Raster)**
1. **Fläche hinzufügen**, Name und Farbe wählen und die **Anlage / den Sensor** zuordnen.
2. **🖌 Im Bild markieren** klicken.
3. **Raster-Drehung** so einstellen, dass die Linien parallel zu den Modulreihen liegen. **Modul-Breite/-Höhe** auf ein Modul stellen und das Raster **verschieben**, bis es auf den Modulen sitzt.
4. Mit dem **Pinsel** die Module anklicken oder überstreichen. **Radieren** entfernt sie wieder.
5. Jede Fläche hat ihr **eigenes Raster**, z. B. Dach und Garage mit unterschiedlicher Ausrichtung.

Alternativ: **✎ Frei zeichnen**. Du klickst die Ecken an, Punkte lassen sich ziehen, Rechtsklick löscht. Getrennte Modulgruppen werden als **Teilflächen** angelegt.

**Modul-Sensoren:** Hat jedes Modul einen eigenen Sensor (Mikrowechselrichter, Optimierer), wählst du mit dem Pinsel **🔌 Modul-Sensor** einen Sensor und klickst das Modul an. Das Modul leuchtet dann einzeln nach seiner eigenen Leistung.

```yaml
areas:
  - name: Strang 1
    source: sensor.h3_6kw_pv1_power  # eigener Leistungssensor der Fläche (W oder kW) – oder Sensor einer Anlage
    system: sensor.pv_ist_w          # gehört zu Anlage (Hervorhebung, Antippen, Auslastung)
    kwp: 3.55                        # optional, für die Auslastung der Fläche
    color: "#f05a28"
    azimuth: 110                     # optional, für ☀/☁
    tilt: 35
    grid: {rotation: 21, x: 37.2, y: 26.7, w: 3.46, h: 6.64, cells: [[0,0],[1,0],[2,0]]}
    cell_sensors: {"0,0": sensor.modul_1}   # optional
  - name: BKW
    source: sensor.bkw_leistung
    color: "#22c55e"
    polygons:
      - [[4.0,43.6],[13.3,46.2],[12.7,50.8],[3.5,48.2]]
area_labels: true
```

**Teil-Stränge:** Besteht eine Anlage aus mehreren Strängen (z. B. PV = PV-1 + PV-2), gib jeder Fläche ihren **eigenen Strang-Sensor** als `source` und die Anlage als `system`. W und kW werden automatisch umgerechnet. Ohne `kwp` wird die Auslastung aus der Anlage gleichmäßig auf ihre Flächen verteilt.

Die Koordinaten beziehen sich auf das Bild (0–100 = Bildbreite). Drehst, verschiebst oder skalierst du das Hausbild, wandern die Flächen mit. In der Ansicht „Uhr“ sind die Flächen ausgeblendet.

---

## Lange Zeiträume & Jahreszeiten

| Button | Zeitraum |
|---|---|
| 30 Tage | die letzten 30 Tage |
| 1 Jahr | die letzten 365 Tage |
| Sommer | April bis September der letzten 12 Monate |
| Winter | Oktober bis März der letzten 12 Monate |

Bei **Sommer** und **Winter** erscheint die jeweils andere Jahreszeit als **gestrichelter Umriss** zum Vergleich (`season_overlay`). Alle Zeiträume ab 7 Tagen nutzen die Langzeitstatistiken, die Home Assistant dauerhaft speichert. 1 Jahr, Sommer und Winter teilen sich dieselben Daten und laden nur einmal.

---

## Gemessener Ertrag (Energiezähler)

Ohne Energiezähler rechnet die Karte den Ertrag aus dem Leistungsverlauf hoch. Das ist genau genug für die Verteilung nach Richtungen, kann aber vom Zähler des Wechselrichters abweichen. Gibst du je Anlage einen **Energiesensor** an (`energy_entity`), nutzt die Karte die echten Messwerte für:

- **Ertrag** in den Kennzahlen. Er heißt dann „Ertrag (gemessen)“.
- **kWh/kWp** und den Vergleich der Anlagen.
- den neuen Eckwert **„Ertrag heute“** (`type: energy_today`).

Geeignet sind Gesamtzähler (z. B. „PV Gesamtertrag“) und täglich zurückgesetzte Zähler (z. B. „PV Tagesertrag“) in Wh, kWh oder MWh. Voraussetzung ist eine Langzeitstatistik, also `state_class: total_increasing` oder `total`. Das ist bei allen Sensoren der Fall, die du im Energie-Dashboard auswählen kannst.

```yaml
sources:
  - name: BKW
    entity: sensor.bkw_leistung
    energy_entity: sensor.bkw_ertrag_gesamt
    kwp: 0.8
  - name: Dach
    entity: sensor.dach_leistung
    energy_entity: sensor.dach_ertrag_gesamt
    kwp: 6.0
corners:
  bottom_right: {type: energy_today}
```

Bei „Gesamt“ wird der gemessene Ertrag nur genutzt, wenn alle Anlagen einen Energiezähler haben. Die Verteilung auf die Himmelsrichtungen kommt weiterhin aus dem Leistungsverlauf.

---

## Ertrag pro kWp

Gibst du die Anlagenleistung in kWp an, zeigt die Karte den **spezifischen Ertrag** in kWh/kWp:

- Bei **Ertrag** steht er unter dem Ertrag der gewählten Anlage.
- Bei mehreren Anlagen erscheint unter den Kennzahlen ein Vergleich, z. B. *Spezifischer Ertrag (1 Jahr): BKW 980 · Dach 1.050 · Gesamt 1.040 kWh/kWp*.

```yaml
sources:
  - {name: BKW, entity: sensor.bkw_leistung, max_power: 800, kwp: 0.8}
  - {name: Dach, entity: sensor.dach_leistung, max_power: 8000, kwp: 6.0}
```

Ohne `kwp` nimmt die Karte die Summe der `kwp`-Angaben aus den Modulfeldern der Anlage. Bei nur einem Sensor gibt es `kwp` auf oberster Ebene.

---

## Mehrere Anlagen

Statt `power_entity` gibst du eine Liste `sources` an, im Editor unter **🔆 Anlagen**. Über der Rose erscheint dann ein Umschalter, z. B. **BKW | Dach | Gesamt**.

```yaml
type: custom:helios-compass-card
title: Helios Compass Card
sources:
  - name: BKW
    entity: sensor.bkw_leistung
    max_power: 800
    modules:
      - {name: Balkon, azimuth: 195, tilt: 90}
  - name: Dach
    entity: sensor.dach_leistung
    max_power: 8000
    modules:
      - {name: Dach Ost, azimuth: 110, tilt: 35, color: '#e040fb'}
      - {name: Dach West, azimuth: 290, tilt: 35, color: '#00e5ff'}
show_total: true
total_name: Gesamt
default_source: total
```

- Jede Anlage hat eine eigene Leistungsskala, eigene Farbstufen und eigene Modulpfeile.
- **Gesamt** summiert alle Anlagen. Die Skala ergibt sich automatisch aus der Summe der `max_power`, gerundet.
- Die Ecke oben links (`type: source`) zeigt immer die Leistung der gewählten Anlage, z. B. „BKW-Leistung“, „Dach-Leistung“ oder „Gesamt-Leistung“.

---

## Hausbild ausrichten

Ein Luftbild (Drohne, Satellit, Screenshot aus einer Karten-App) legst du z. B. nach `/config/www/helios/haus.png`. Es ist dann unter `/local/helios/haus.png` erreichbar. Das Bild ist optional, ohne Bild bleibt die Mitte frei.

So richtest du es im Editor unter **🏠 Hausbild** aus:

1. **Drehung:** So drehen, dass Norden oben ist. In Google Maps ist Norden immer oben, dort siehst du die richtige Lage deines Hauses.
2. **Verschieben:** Das Haus genau in die Mitte des Kompasses setzen.
3. **Bildgröße:** passend skalieren.
4. **Rund zuschneiden:** damit nichts über den Kompass hinausragt.

```yaml
image: /local/helios/haus.png
image_rotation: -32.5
image_offset_x: 4
image_offset_y: -6
image_scale: 1.1
image_clip: true
```

---

## Modulausrichtung

```yaml
modules:
  - name: Balkon
    azimuth: 195     # 90 = Ost, 180 = Süd, 270 = West
    tilt: 90         # Neigung in Grad (optional)
    kwp: 0.8         # optional, erscheint im Tooltip
    color: '#ff9800' # optional
```

Globale `modules` erscheinen bei jeder Anlage. Modulfelder innerhalb einer Anlage erscheinen nur bei dieser Anlage und bei „Gesamt“.

---

## Leistungsklassen & Farben

Ohne Angabe gibt es 9 Farbstufen von 0 bis `max_power`. Eigene Stufen:

```yaml
color_stops:
  - {value: 0, color: '#1e40af'}
  - {value: 200, color: '#22c55e'}
  - {value: 500, color: '#facc15'}
  - {value: 700, color: '#dc2626'}
```

Jede Stufe beginnt bei `value` und reicht bis zur nächsten Stufe. Die letzte Stufe gilt ab ihrem Wert aufwärts.

---

## Werte in den Ecken

```yaml
corners:
  top_left:     {type: source}                       # Leistung der gewählten Anlage
  top_right:    {type: azimuth, name: Sonnenazimut}
  bottom_left:  {type: elevation, name: Sonnenhöhe}
  bottom_right: {entity: sensor.tagesertrag, name: Heute, unit: ' kWh', decimals: 2}
```

| Typ | Anzeige |
|---|---|
| `type: source` | Leistung der gewählten Anlage (bei „Gesamt“ die Summe) |
| `type: total` | Gesamtleistung aller Anlagen (immer die Summe) |
| `type: utilization` | Auslastung der gewählten Anlage in % |
| `type: energy_today` | Ertrag heute der gewählten Anlage (braucht `energy_entity`) |
| `entity: …` | beliebige Entität, optional mit `unit` und `decimals` |
| `type: azimuth` | aktueller Sonnenazimut |
| `type: elevation` | aktuelle Sonnenhöhe |
| `type: moon_phase` | Mondphase (z. B. „Zunehmender Mond“) |
| `type: moon_illum` | Mond beleuchtet in % |
| `type: moon_azimuth` / `moon_elevation` | aktueller Mondazimut / Mondhöhe |
| `null` | Ecke ausblenden |

`name` ist immer optional. Bei Leistungswerten (`type: source` oder Entitäten in W/kW) legst du mit `power_unit: W` oder `power_unit: kW` die Einheit pro Ecke fest.

Die Standardbelegung: oben links die Leistung der gewählten Anlage, oben rechts der Sonnenazimut, unten links die Sonnenhöhe, unten rechts leer.

---

## Alle Optionen

### Allgemein & Darstellung

| Option | Standard | Beschreibung |
|---|---|---|
| `power_entity` | **Pflicht**¹ | Leistungssensor in W oder kW, wird automatisch umgerechnet |
| `title` | `Helios Compass Card` | Kartentitel, `""` blendet ihn aus |
| `max_power` | `8000` | Obergrenze der Leistungsklassen in W, z. B. `800` für ein BKW |
| `legend_label` | `PV-Leistung` | Beschriftung der Farbskala |
| `energy_entity` | – | Ertragszähler in Wh/kWh (bei nur einem Sensor), für gemessenen Ertrag |
| `kwp` | Summe aus `modules` | Anlagenleistung in **kWp** für kWh/kWp (bei nur einem Sensor), z. B. 750 Wp = `0.75` |
| `power_unit` | `auto` | Leistung anzeigen in `W`, `kW` oder automatisch (`auto`, ab 1000 W in kW) |
| `power_style` | `both` | Ansicht „Leistung“: `both` (Linie mit Punkten), `line`, `dots`, `area` (Fläche; ab 7 Tagen Ø und Maximum je Richtung) oder `bars` (Höchstleistung je Richtung) |
| `sector_labels` | `false` | Wert an der Spitze jedes Balkens anzeigen (% bei „Zeit“, kWh bei „Ertrag“, W/kW bei „Ø Leistung“ und Leistungs-Balken) |
| `label_toggle` | `true` | %-Knopf neben dem ☀ zum Ein-/Ausblenden der Balkenwerte (wird gemerkt) |
| `sector_labels_min` | `20` | nur Balken beschriften, die mindestens x % so groß sind wie der größte |
| `energy_display` | `absolute` | Ansicht „Ertrag“: `absolute` (kWh je Richtung) oder `percent` (Anteil in %) |
| `show_utilization` | `true` | Auslastungszeile mit % je Anlage und gesamt |
| `utilization_base` | `kwp` | Auslastung bezogen auf `kwp` (ohne kWp: max. Leistung) oder `max_power` |
| `sun_marker` | `arrow` | Sonnenmarker: `arrow`, `circle`, `sun`, `dot` oder `none` |
| `sun_marker_position` | `edge` | `edge` (am Rand) oder `elevation` (auf Sonnenhöhe) |
| `sun_marker_color` | `#f57c00` | Farbe des Sonnenmarkers |
| `moon_marker` | `none` | `moon` (Mondsymbol mit aktueller Phase), `dot` oder `none` |
| `moon_marker_position` | `edge` | `edge` (am Rand) oder `elevation` (auf Mondhöhe) |
| `moon_marker_color` | `#fff8dc` | Farbe des beleuchteten Monds |
| `moon_below_horizon` | `false` | Mond auch unter dem Horizont zeigen (blass) |
| `moon_path` | `false` | Mondbahn (aktueller bzw. nächster Durchgang) mit Mondaufgang ☾↑ und Monduntergang ☾↓ |
| `moon_toggle` | `true` | ☾-Knopf in der Karte zum Ein-/Ausblenden von Mond und Mondbahn (wird gemerkt) |
| `metric` | `time` | Standard-Ansicht: `areas`, `power`, `time`, `energy`, `avg_power`, `shading` oder `clock` |
| `show_metric_switch` | `true` | Umschalter Zeit / Ertrag / Ø Leistung / Schatten anzeigen |
| `show_stats` | `true` | Kennzahlen-Zeile anzeigen |
| `show_legend` | `true` | Farbskala anzeigen |
| `ranges` | alle | angezeigte Zeitraum-Buttons: `today`, `1h`, `8h`, `12h`, `24h`, `7d`, `14d`, `30d`, `1y`, `summer`, `winter` |
| `season_overlay` | `true` | bei Sommer/Winter die andere Jahreszeit gestrichelt zeigen |
| `show_sun_paths` | `true` | Sonnenbahnen einzeichnen (Standardzustand) |
| `sun_path_toggle` | `true` | ☀-Knopf in der Karte zum Ein-/Ausblenden der Sonnenbahnen (wird gemerkt) |
| `metrics` | alle | angezeigte Ansichten im Umschalter: `areas`, `power`, `time`, `energy`, `avg_power`, `shading`, `clock` |
| `sun_paths` | `[today, summer, winter]` | welche Bahnen: heute, 21.6., 21.12. |
| `elevation_bands` | `9` | Schatten-Ansicht: Anzahl Höhenringe (9 = 10°) |
| `default_range` | `8h` | Start-Zeitraum |
| `sectors` | `36` | Anzahl Richtungssektoren (36 = 10° breit, 16 = Kompassrichtungen) |
| `sector_opacity` | `0.8` | Deckkraft der Sektoren |
| `color_stops` | 9 Stufen bis `max_power` | Liste aus `{value, color}` |
| `modules` | – | Modulfelder für alle Anlagen |
| `corners` | siehe oben | Werte in den vier Ecken |
| `areas` | – | markierte Flächen im Hausbild, siehe „Stränge im Hausbild markieren“ |
| `area_labels` | `true` | Beschriftung auf den Flächen |
| `area_toggle` | `true` | ▦-Knopf in der Karte zum Ein-/Ausblenden der Flächen (wird gemerkt) |
| `area_summary` | `areas` | Summenzeile mit Leistung je Fläche und Gesamt: `areas` (nur Ansicht „Flächen“), `always` (alle Ansichten) oder `off` |

¹ Entfällt, wenn `sources` genutzt wird.

### Hausbild

| Option | Standard | Beschreibung |
|---|---|---|
| `image` | – | Pfad zum Hausbild (optional) |
| `image_scale` | `0.8` | Bildgröße relativ zum Kompass |
| `image_rotation` | `0` | Drehung in Grad, positiv = im Uhrzeigersinn |
| `image_offset_x` | `0` | Verschieben in % des Kompassradius, + = rechts (Osten) |
| `image_offset_y` | `0` | Verschieben in % des Kompassradius, + = oben (Norden) |
| `image_opacity` | `1` | Deckkraft des Bildes |
| `image_clip` | `false` | Bild rund auf den Kompass zuschneiden |

### Mehrere Anlagen

| Option | Standard | Beschreibung |
|---|---|---|
| `sources` | – | Liste der Anlagen, siehe unten |
| `show_total` | `true` | „Gesamt“ als Summe anzeigen (bei mehreren Anlagen) |
| `total_name` | `Gesamt` | Bezeichnung der Summe |
| `total_max_power` | automatisch | Skala für „Gesamt“ |
| `total_color_stops` | automatisch | Farbstufen für „Gesamt“ |
| `default_source` | erste Anlage | Start-Anlage: Entität oder `total` |

**Je Anlage in `sources`:**

| Option | Beschreibung |
|---|---|
| `entity` | **Pflicht**¹, Leistungssensor (W oder kW) |
| `entities` | ¹ alternativ: Liste mehrerer Sensoren, die addiert werden (z. B. PV-1 + PV-2), W und kW gemischt möglich |
| `name` | Name im Umschalter und in der Legende |
| `max_power` | Obergrenze der Leistungsklassen dieser Anlage |
| `kwp` | Anlagenleistung in kWp (für kWh/kWp) |
| `energy_entity` | Ertragszähler dieser Anlage (Wh/kWh) |
| `color_stops` | eigene Farbstufen |
| `modules` | eigene Modulfelder |
| `legend_label` | eigene Beschriftung der Farbskala |

### Erweitert

| Option | Standard | Beschreibung |
|---|---|---|
| `sun_entity` | `sun.sun` | Quelle für den aktuellen Sonnenstand |
| `stats_type` | `mean` | ab 7 Tagen: Stundenmittel (`mean`) oder Spitze (`max`) |
| `refresh_interval` | `300` | Verlauf neu laden alle x Sekunden |
| `latitude` / `longitude` | HA-Standort | Standort überschreiben |
| `language` | `auto` | Sprache der Karte: `auto` (wie Home Assistant), `de` oder `en` |
| `theme` | `auto` | Farbschema: `auto` (HA-Theme), `light` (hell), `dark` (dunkel), `gold`, `aurora` (Nordlicht), `ember` (Glut), `inferno`, `muspel` (Muspelheim), `frost` (hell), `glacier` (Frost blau), `midnight` – gilt nur für diese Karte |
| `unit_factor` | automatisch | Umrechnungsfaktor auf W, nur nötig bei ungewöhnlichen Einheiten |

---

## Update-Benachrichtigung

Wenn du die Karte über HACS installiert hast, erscheinen neue Versionen automatisch unter **Einstellungen → Updates** und in HACS.

Optional bekommst du eine Push-Nachricht aufs Handy. Den genauen Namen der Update-Entität findest du unter Einstellungen → Entitäten mit der Suche nach „helios“.

```yaml
alias: Helios Compass Card – Update verfügbar
triggers:
  - trigger: state
    entity_id: update.helios_compass_card_update
    to: "on"
actions:
  - action: notify.mobile_app_DEIN_HANDY
    data:
      title: "☀️ Helios Compass Card"
      message: >
        Version {{ state_attr('update.helios_compass_card_update', 'latest_version') }} ist verfügbar.
      data:
        url: /config/updates
        clickAction: /config/updates
mode: single
```

---

## Hinweise & Fehlerbehebung

- **Hausbild wird nicht angezeigt** (z. B. in der Companion-App):
  - Verwende einen **relativen Pfad** wie `/local/helios/haus.png`, keine Adresse wie `http://192.168.…` oder `http://homeassistant.local…`. Die App erreicht lokale Adressen unterwegs nicht.
  - Die Datei muss in `/config/www/` liegen. Hast du den Ordner `www` neu angelegt, starte Home Assistant einmal neu.
  - Achte auf Groß- und Kleinschreibung: `Haus.PNG` ist nicht dasselbe wie `haus.png`.
  - Sehr große Fotos (über 2–3 MB) verkleinern, damit sie auf dem Handy schnell laden.
  - In der App einmal **Einstellungen → Companion App → Fehlerbehebung → Frontend-Cache zurücksetzen**.
  - Kann die Karte das Bild nicht laden, zeigt sie unten einen Hinweis mit dem Pfad.

- **„Custom element doesn't exist: helios-compass-card“:** Die JS-Datei wurde nicht geladen.
  - Prüfe, ob `/hacsfiles/helios-compass-card/helios-compass-card.js` im Browser Code anzeigt.
  - Prüfe, ob die Ressource unter Einstellungen → Dashboards → Ressourcen eingetragen ist.
  - Lade danach mit Strg+F5 neu.
- **Zeiträume ab 7 Tagen** nutzen die Langzeitstatistiken. Der Sensor braucht dafür `state_class: measurement`. Fehlen sie, nutzt die Karte den normalen Verlauf, soweit der Recorder so weit zurückreicht.
- **1 bis 24 Stunden** stammen aus dem Recorder-Verlauf mit 1- bzw. 5-Minuten-Auflösung.
- Ohne `energy_entity` berechnet die Karte den **Ertrag** aus dem Leistungsverlauf. Er kann daher leicht vom Zählerstand des Wechselrichters abweichen. Mit Energiezähler ist er gemessen.
- Ab 7 Tagen ist die **Spitze für „Gesamt“** eine obere Abschätzung, weil stündliche Höchstwerte addiert werden.
- Zahlen, Datum und Uhrzeit folgen der eingestellten Sprache. Die Karte unterstützt den hellen und dunklen Modus über die Theme-Farben von Home Assistant.

---

## Changelog

| Version | Änderungen |
|---|---|
| **1.20.0** | 🌙 Mondbahn (`moon_path`): aktueller bzw. nächster Durchgang des Monds mit Stundenmarken, Auf- und Untergang; ☾-Knopf in der Karte zum Ein-/Ausblenden des Monds (`moon_toggle`) |
| **1.19.0** | 🌙 Mond in der Rose: Symbol mit echter Mondphase, am Rand oder auf Mondhöhe (`moon_marker`, `moon_marker_position`, `moon_marker_color`, `moon_below_horizon`); neue Eckwerte Mondphase, Beleuchtung, Mondazimut und Mondhöhe – lokal berechnet, kein Sensor nötig |
| **1.18.0** | ▦-Knopf in der Karte zum Ein-/Ausblenden der Flächen im Hausbild (`area_toggle`) |
| **1.17.0** | Neue Ansicht „Flächen“ (nur Stränge im Bild, ohne Balken); Summenzeile je Fläche + Gesamt (`area_summary`); Eckwert „Gesamtleistung aller Anlagen“ (`type: total`); verständlichere Hinweise bei den Flächen |
| **1.16.0** | Flächen mit eigenem Strang-Sensor (`source`, W/kW automatisch) und Zuordnung zur Anlage (`system`, `kwp`); Anlagen aus mehreren Sensoren (`entities`); Sensor-IDs ohne „sensor.“ werden ergänzt |
| **1.15.0** | Stränge im Hausbild markieren: drehbares Raster mit Pinsel/Radierer oder frei zeichnen; Flächen live nach Auslastung eingefärbt, ☀/☁ aus Ausrichtung, Antippen wählt die Anlage; optional Sensor je Modul |
| **1.14.0** | Neue Ansicht „Uhr“: Heatmap mit Uhrzeit als Winkel und Tagen/Wochen als Ringe, Linie für „jetzt“ |
| **1.13.0** | %-Knopf in der Karte zum Ein-/Ausblenden der Balkenwerte (`label_toggle`); kompakterer Umschalter; Anzeige „1,00 kWh“ statt „1.000 Wh“ |
| **1.12.0** | Werte an den Balkenspitzen einblendbar (`sector_labels`, `sector_labels_min`) |
| **1.11.1** | Wartungsversion für die Aufnahme in den HACS-Store (Prüfung vollständig bestanden) |
| **1.11.0** | Ansicht „Leistung“ wahlweise als Linie mit Punkten, nur Linie, nur Punkte, Fläche oder Balken (`power_style`) |
| **1.10.0** | Neue Ansicht „Leistung“: Leistungsverlauf als Punkte/Linie nach Sonnenrichtung mit Punkt für die aktuelle Leistung, Ringe in W/kW |
| **1.9.0** | Zeitraum „Heute“; Ansicht „Ertrag“ in kWh je Richtung (`energy_display`); Leistungseinheit W/kW wählbar (Karte und je Ecke); Auslastung in % je Anlage und gesamt (Zeile und Eckwert); Sonnenmarker als Pfeil, Kreis, Sonnensymbol oder Punkt, am Rand oder auf Sonnenhöhe |
| **1.8.0** | Englische Übersetzung (Karte, Editor, README); Sprache automatisch nach HA-Benutzer, Option `language`; englische Himmelsrichtungen (E statt O) |
| **1.7.1** | Hausbild als HTML-Ebene statt SVG, dadurch zuverlässig auch in der Companion-App (iOS/Android); Hinweis, wenn das Bild nicht geladen werden kann |
| **1.7.0** | Energiezähler je Anlage (`energy_entity`): gemessener Ertrag und kWh/kWp; neuer Eckwert „Ertrag heute“ (`type: energy_today`) |
| **1.6.1** | ☀-Knopf zum Ein-/Ausblenden der Sonnenbahnen; Ansichten im Umschalter wählbar (z. B. ohne „Schatten“); Editor blendet Einzel-Sensor aus, wenn Anlagen angelegt sind; kürzere Feldbezeichnungen |
| **1.6.0** | Sonnenbahnen (heute mit Auf-/Untergang, 21.6., 21.12.); Ansicht „Schatten“ (Richtung × Sonnenhöhe); Zeiträume 30 Tage, 1 Jahr, Sommer, Winter mit Vergleich; kWp je Anlage und spezifischer Ertrag kWh/kWp |
| **1.5.1** | Die Ecke oben links folgt bei mehreren Anlagen automatisch der Auswahl, auch bei älteren Konfigurationen |
| **1.5.0** | Grafischer Editor für alle Optionen: Listen für Anlagen, Modulfelder und Farbstufen mit Farbwähler; Ecken mit Einheit und Nachkommastellen |
| **1.4.0** | Hausbild verschieben und rund zuschneiden, feinere Drehung; Zeitraum 12 Std.; Name „Helios Compass Card“ |
| **1.3.0** | Mehrere Anlagen mit Umschalter und Summe „Gesamt“; Anzeige in kW ab 1000 W |
| **1.2.1** | Ringbeschriftung passt sich ohne Hausbild an |
| **1.2.0** | Ansichten Zeit / Ertrag / Ø Leistung, Kennzahlen, Modulausrichtung, erster grafischer Editor |
| **1.1.0** | Solarrose mit Sektoren statt Punkten |
| **1.0.0** | Erste Version |

---

## ☕ Unterstützen

Dir gefällt die Helios Compass Card? Über einen Kaffee freue ich mich sehr:

<a href="https://buymeacoffee.com/muhkuh666"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=%E2%98%95&slug=muhkuh666&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff" alt="Buy Me a Coffee" height="42"></a>

☕ [Buy Me a Coffee: Muhkuh666](https://buymeacoffee.com/muhkuh666)

---

## Lizenz

[MIT](https://raw.githubusercontent.com/muhkuh666/helios-compass-card/v1.12.0/LICENSE) © muhkuh666
