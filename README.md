<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Timetable Genie — University Timetable Generator (대학 시간표 자동 생성기)

**A Java Swing desktop app that reads a university course-list spreadsheet (`.xlsx`) and ranks up to five timetable candidates from the courses and scheduling preferences you choose. 개설 과목 엑셀에서 수강신청 시간표 후보를 조합·점수화해 추천하는 대학 시간표 생성기입니다.**

Timetable Genie was built as a Java Programming course project. It explores course combinations with recursive backtracking, scores each valid schedule by your preference order (Monday/Friday off, avoiding first-period classes, required major or general courses, maximum credits), and shows the top results as A–E.

It is a **planning tool** for comparing 시간표 before course registration, not an automatic registration service. Despite the occasional "random recommender" label, the engine ranks combinations by score rather than drawing them at random.

<p>
  <img src="https://img.shields.io/badge/Java-Swing-E76F00?logo=openjdk&logoColor=white" alt="Java Swing">
  <img src="https://img.shields.io/badge/dependencies-none%20(JDK%20only)-2ea44f" alt="No external dependencies">
  <img src="https://img.shields.io/badge/input-.xlsx%20course%20list-217346" alt="Input: .xlsx course list">
  <img src="https://img.shields.io/badge/algorithm-backtracking%20%2B%20scoring-6f42c1" alt="Backtracking and scoring">
  <img src="https://img.shields.io/badge/type-course%20project-lightgrey" alt="Course project">
</p>

## Features

| Area | What the application does |
| --- | --- |
| Course import | Loads an `.xlsx` course list with a parser written on the JDK's `java.util.zip` and `javax.xml.parsers` APIs |
| Search & filters | Searches by course name; filters by department, academic year (1–5), course category (`전필`, `전선`, `교필`, `교선`) and credits |
| Required courses | Marks selected courses with **★필수** so they appear in every candidate, and warns when two required courses overlap |
| Preferences | Sets a maximum credit load (spinner, default 18, range 1–30); checks **월요일 공강** / **금요일 공강**; orders the strategies **최대학점**, **1교시 배척**, **전필 우선**, **교필 우선** with **▲ 위로 / ▼ 아래로** |
| Recommendations | Generates combinations in a background thread, scores them, drops near-duplicate schedules and lists up to five candidates (A–E) with credits and score |
| Review | Draws a Monday–Friday grid (09:00–18:00); clicking a course cell shows its details and up to five alternatives from the same department and category |

## How it works

```mermaid
flowchart TD
    A["Load .xlsx course list"] --> B["Parse first worksheet<br/>(department, year, category, code, name, credits, instructor, time)"]
    B --> C["Search and filter courses"]
    C --> D["Add courses and mark ★필수"]
    D --> E{"Required courses<br/>overlap?"}
    E -- yes --> F["Conflict warning,<br/>adjust selection"]
    F --> D
    E -- no --> G["Group optional courses by<br/>department, base name, day, start time"]
    G --> H["Backtracking DFS<br/>(skip on time conflict or over max credits,<br/>stop at 300 candidates)"]
    H --> I["Score by strategy order,<br/>credits and course count"]
    I --> J["Sort, drop schedules sharing<br/>80% or more courses, keep top 5"]
    J --> K["Show A–E on the weekly grid<br/>with details and alternatives"]
```

Scoring details from `Engine.calcScore`:

- Every schedule starts at 50 points.
- Each strategy gets a weight of `(number of strategies − position) × 10`, so strategies listed higher count more. Checked day-off options are placed ahead of the ordered strategy list.
- A schedule with no class starting at or before 09:00 gets 5 extra points, plus `credits × 3` and `course count × 5`.
- Ties are broken by more courses, then by more credits.
- Two schedules count as near-duplicates when at least 80% of the larger one shares the same course name, day and start time.

## Quickstart

**Requirements:** a JDK with `javac` and `java` on your PATH, and a graphical desktop. Swing, ZIP and XML handling come from the JDK, so no Maven, Gradle or external libraries are needed.

```bash
git clone https://github.com/homesweetlove/timetable-genie.git
cd timetable-genie
javac -encoding UTF-8 TimetableApp.java
java TimetableApp
```

### Usage

1. Click **엑셀 파일 불러오기 (.xlsx)** to import a course file.
2. Search or filter the course list, select courses, then click **추가 ▼**.
3. In the selected-course table, check **★필수** for courses that must be included.
4. Set the maximum credits, tick the Monday/Friday day-off boxes, and reorder strategies with **▲ 위로 / ▼ 아래로**.
5. Click **시간표 생성**, then pick recommendation A–E to view its timetable.
6. Click a course cell to see course details and alternative courses.

## Spreadsheet format

The importer reads the first worksheet (`xl/worksheets/sheet1.xml`, or the first sheet entry it finds). It skips the first row and reads fixed column positions instead of detecting header names:

| Excel column | Expected value |
| --- | --- |
| A | Department / major |
| B | Academic year (number) |
| C | Course category, e.g. `전필`, `전선`, `교필`, `교선` |
| D | Course code |
| E | Course name |
| F | Credits (number) |
| G | Unused by the parser |
| H | Instructor |
| I | Day, time and optionally room, e.g. `월1-2(09:00-10:30)(101호)` |

Column I must contain a Korean weekday followed later by a parenthesized `HH:MM-HH:MM` range. Rows with fewer than 9 columns, an unreadable credit value, or no recognizable meeting time are skipped, as are rows whose department cell is empty, repeats the header, or starts with `*` or `2026`.

No sample course data is bundled. Use a spreadsheet you are authorized to access and share.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Java |
| UI | Java Swing (`JFrame`, `JTable`, `JList`, `JSpinner`), system look and feel |
| Spreadsheet parsing | `java.util.zip.ZipFile` + `javax.xml.parsers` (DOM), no Apache POI |
| Scheduling | Recursive backtracking (DFS) over grouped course sections, weighted scoring, similarity-based de-duplication |
| Build | `javac` / `java` directly, no build tool |

## Repository Structure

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

## Known Limitations

- Import targets one spreadsheet layout and reads a single recognized meeting time per row.
- The grid shows Monday–Friday, 09:00–18:00. Saturday classes can be parsed, but they are not drawn on the grid, and classes outside those hours may not appear as expected.
- Search stops after 300 candidate schedules, so the top five are not a guaranteed global optimum for large inputs.
- Alternative courses share the department and category only; they are not guaranteed equivalents.
- Enrollment capacity, prerequisites, real-time registration results and academic policies are not checked.
- This is a desktop course project, not an official university system.

## Project Background

The project set out to cut the repeated manual work of comparing possible class schedules while practising Java GUI development, spreadsheet parsing and backtracking search. Source comments mark the parts written with AI assistance.
