<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

# Timetable Genie — University Timetable Generator (대학 시간표 자동 생성기)

**Eine Java-Swing-Desktop-App, die eine Tabellenkalkulation mit der universitären Kursliste (`.xlsx`) einliest und bis zu fünf Stundenplan-Kandidaten anhand der gewählten Kurse und Planungspräferenzen rangiert. 개설 과목 엑셀에서 수강신청 시간표 후보를 조합·점수화해 추천하는 대학 시간표 생성기입니다.**

Timetable Genie wurde als Projekt im Kurs Java Programming erstellt. Es erkundet Kurskombinationen mit rekursivem Backtracking, bewertet jeden gültigen Stundenplan nach der Präferenzreihenfolge (Montag/Freitag frei, erste Unterrichtsstunde vermeiden, Pflichtkurse im Hauptfach oder im allgemeinbildenden Bereich, maximale Credits) und zeigt die besten Ergebnisse als A–E.

Es ist ein **Planungswerkzeug** zum Vergleichen von 시간표 vor der Kursanmeldung, kein automatischer Anmeldedienst. Trotz der gelegentlichen Bezeichnung "random recommender" rangiert die Engine Kombinationen nach Punktzahl, statt sie zufällig zu ziehen.

<p>
  <img src="https://img.shields.io/badge/Java-Swing-E76F00?logo=openjdk&logoColor=white" alt="Java Swing">
  <img src="https://img.shields.io/badge/dependencies-none%20(JDK%20only)-2ea44f" alt="No external dependencies">
  <img src="https://img.shields.io/badge/input-.xlsx%20course%20list-217346" alt="Input: .xlsx course list">
  <img src="https://img.shields.io/badge/algorithm-backtracking%20%2B%20scoring-6f42c1" alt="Backtracking and scoring">
  <img src="https://img.shields.io/badge/type-course%20project-lightgrey" alt="Course project">
</p>

## Funktionen

| Bereich | Was die Anwendung tut |
| --- | --- |
| Kursimport | Lädt eine `.xlsx`-Kursliste mit einem Parser, der auf den JDK-APIs `java.util.zip` und `javax.xml.parsers` aufbaut |
| Suche und Filter | Sucht nach Kursnamen; filtert nach Fachbereich, Studienjahr (1–5), Kurskategorie (`전필`, `전선`, `교필`, `교선`) und Credits |
| Pflichtkurse | Markiert ausgewählte Kurse mit **★필수**, damit sie in jedem Kandidaten erscheinen, und warnt, wenn sich zwei Pflichtkurse zeitlich überschneiden |
| Präferenzen | Setzt eine maximale Credit-Last (Drehfeld, Standard 18, Bereich 1–30); aktiviert **월요일 공강** / **금요일 공강**; ordnet die Strategien **최대학점**, **1교시 배척**, **전필 우선**, **교필 우선** mit **▲ 위로 / ▼ 아래로** |
| Empfehlungen | Erzeugt Kombinationen in einem Hintergrundthread, bewertet sie, verwirft nahezu doppelte Stundenpläne und listet bis zu fünf Kandidaten (A–E) mit Credits und Punktzahl |
| Prüfung | Zeichnet ein Raster Montag–Freitag (09:00–18:00); ein Klick auf eine Kurszelle zeigt deren Details und bis zu fünf Alternativen aus demselben Fachbereich und derselben Kategorie |

## Funktionsweise

```mermaid
flowchart TD
    A[".xlsx-Kursliste laden"] --> B["Erstes Arbeitsblatt parsen<br/>(Fachbereich, Jahr, Kategorie, Code, Name, Credits, Lehrkraft, Zeit)"]
    B --> C["Kurse suchen und filtern"]
    C --> D["Kurse hinzufügen und ★필수 markieren"]
    D --> E{"Überschneiden sich<br/>Pflichtkurse?"}
    E -- ja --> F["Konfliktwarnung,<br/>Auswahl anpassen"]
    F --> D
    E -- nein --> G["Optionale Kurse nach Fachbereich,<br/>Basisname, Tag, Startzeit gruppieren"]
    G --> H["Backtracking-DFS<br/>(überspringen bei Zeitkonflikt oder Überschreiten der max. Credits,<br/>Stopp bei 300 Kandidaten)"]
    H --> I["Bewerten nach Strategiereihenfolge,<br/>Credits und Kursanzahl"]
    I --> J["Sortieren, Stundenpläne mit<br/>80% oder mehr gemeinsamen Kursen verwerfen, Top 5 behalten"]
    J --> K["A–E im Wochenraster anzeigen<br/>mit Details und Alternativen"]
```

Bewertungsdetails aus `Engine.calcScore`:

- Jeder Stundenplan startet bei 50 Punkten.
- Jede Strategie erhält das Gewicht `(Anzahl der Strategien − Position) × 10`, sodass weiter oben stehende Strategien stärker zählen. Aktivierte freie Tage werden vor die geordnete Strategieliste gesetzt.
- Ein Stundenplan ohne Unterricht, der um 09:00 oder früher beginnt, erhält 5 Extra-Punkte, plus `Credits × 3` und `Kursanzahl × 5`.
- Gleichstände werden zuerst nach mehr Kursen, dann nach mehr Credits entschieden.
- Zwei Stundenpläne gelten als nahezu doppelt, wenn mindestens 80% des größeren dieselben Kursnamen, Tage und Startzeiten teilen.

## Schnellstart

**Voraussetzungen:** ein JDK mit `javac` und `java` im PATH sowie ein grafischer Desktop. Swing, ZIP und XML-Verarbeitung stammen aus dem JDK, daher werden weder Maven, Gradle noch externe Bibliotheken benötigt.

```bash
git clone https://github.com/homesweetlove/timetable-genie.git
cd timetable-genie
javac -encoding UTF-8 TimetableApp.java
java TimetableApp
```

### Verwendung

1. Klicke auf **엑셀 파일 불러오기 (.xlsx)**, um eine Kursdatei zu importieren.
2. Durchsuche oder filtere die Kursliste, wähle Kurse aus und klicke dann auf **추가 ▼**.
3. Aktiviere in der Tabelle der ausgewählten Kurse **★필수** für Kurse, die enthalten sein müssen.
4. Setze die maximalen Credits, aktiviere die Kontrollkästchen für freie Montage/Freitage und ordne die Strategien mit **▲ 위로 / ▼ 아래로** neu.
5. Klicke auf **시간표 생성** und wähle dann Empfehlung A–E, um deren Stundenplan anzuzeigen.
6. Klicke auf eine Kurszelle, um Kursdetails und alternative Kurse zu sehen.

## Tabellenformat

Der Importer liest das erste Arbeitsblatt (`xl/worksheets/sheet1.xml` oder den ersten gefundenen Blatteintrag). Er überspringt die erste Zeile und liest feste Spaltenpositionen, statt Kopfzeilennamen zu erkennen:

| Excel-Spalte | Erwarteter Wert |
| --- | --- |
| A | Fachbereich / Hauptfach |
| B | Studienjahr (Zahl) |
| C | Kurskategorie, z. B. `전필`, `전선`, `교필`, `교선` |
| D | Kurscode |
| E | Kursname |
| F | Credits (Zahl) |
| G | Vom Parser ungenutzt |
| H | Lehrkraft |
| I | Tag, Zeit und optional Raum, z. B. `월1-2(09:00-10:30)(101호)` |

Spalte I muss einen koreanischen Wochentag enthalten und später einen in Klammern gesetzten Bereich `HH:MM-HH:MM`. Zeilen mit weniger als 9 Spalten, einem unlesbaren Credit-Wert oder ohne erkennbare Unterrichtszeit werden übersprungen, ebenso Zeilen, deren Fachbereichszelle leer ist, die Kopfzeile wiederholt oder mit `*` oder `2026` beginnt.

Es sind keine Beispiel-Kursdaten enthalten. Verwende eine Tabellenkalkulation, auf die du zugreifen und die du teilen darfst.

## Tech-Stack

| Schicht | Technologie |
| --- | --- |
| Sprache | Java |
| UI | Java Swing (`JFrame`, `JTable`, `JList`, `JSpinner`), System-Look-and-Feel |
| Tabellenparsing | `java.util.zip.ZipFile` + `javax.xml.parsers` (DOM), kein Apache POI |
| Stundenplanung | Rekursives Backtracking (DFS) über gruppierte Kursabschnitte, gewichtete Bewertung, ähnlichkeitsbasierte Deduplizierung |
| Build | `javac` / `java` direkt, kein Build-Werkzeug |

## Repository-Struktur

```text
timetable-genie/
├── TimetableApp.java   # Swing UI, XLSX reader, scheduling engine
├── README.md           # English
├── README.ko.md        # 한국어
├── README.ja.md        # 日本語
├── README.zh-CN.md     # 简体中文
├── README.es.md        # Español
├── README.de.md        # Deutsch
└── README.fr.md        # Français
```

## Bekannte Einschränkungen

- Der Import zielt auf ein Tabellenlayout und liest pro Zeile eine einzelne erkannte Unterrichtszeit.
- Das Raster zeigt Montag–Freitag, 09:00–18:00. Samstagskurse können geparst werden, werden aber nicht im Raster gezeichnet, und Kurse außerhalb dieser Zeiten erscheinen möglicherweise nicht wie erwartet.
- Die Suche stoppt nach 300 Kandidaten-Stundenplänen, daher sind die Top fünf bei großen Eingaben kein garantiertes globales Optimum.
- Alternative Kurse teilen nur Fachbereich und Kategorie; sie sind keine garantierten Äquivalente.
- Einschreibekapazität, Voraussetzungen, Echtzeit-Anmeldeergebnisse und akademische Richtlinien werden nicht geprüft.
- Dies ist ein Desktop-Kursprojekt, kein offizielles Universitätssystem.

## Projekthintergrund

Das Projekt sollte die wiederholte manuelle Arbeit beim Vergleich möglicher Stundenpläne verringern und dabei Java-GUI-Entwicklung, Tabellenparsing und Backtracking-Suche üben. Quellkommentare kennzeichnen die Teile, die mit KI-Unterstützung geschrieben wurden.
