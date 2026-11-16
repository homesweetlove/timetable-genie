[![English](https://img.shields.io/badge/README-English-24292f?style=for-the-badge)](./README.md) [![한국어](https://img.shields.io/badge/README-%ED%95%9C%EA%B5%AD%EC%96%B4-24292f?style=for-the-badge)](./README.ko.md)

# Timetable Genie

**Turn a course list into timetable options that reflect your priorities.**

Timetable Genie is a Java Swing desktop application made as a Java Programming course project. It reads a university course-list spreadsheet, lets students choose courses and scheduling preferences, and displays up to five ranked timetable candidates.

It is a **planning tool**, not an automatic course-registration service. The current generator scores valid combinations rather than selecting them purely at random.

## What it does

| Area | In the application |
| --- | --- |
| Course import | Load an `.xlsx` course list using a parser built with the Java standard library |
| Search & filters | Search by name; filter by department, year, course category and credits |
| Required courses | Mark selected courses as mandatory and detect schedule conflicts |
| Preferences | Set a maximum credit load; prefer Mondays/Fridays off, fewer early classes, or required course categories |
| Recommendations | Generate, score, de-duplicate and display up to five timetable candidates (A–E) |
| Review | View a Monday–Friday timetable, course details and up to five alternative courses |

## Run locally

**Requirements:** JDK installed and available as `javac` and `java` on your PATH. The application uses Swing and Java's built-in XML/ZIP APIs; no Maven, Gradle or external libraries are required.

```bash
git clone https://github.com/homesweetlove/timetable-genie.git
cd timetable-genie
javac -encoding UTF-8 TimetableApp.java
java TimetableApp
```

The app opens a desktop window. A graphical desktop environment is required.

## How to use it

1. Click **엑셀 파일 불러오기 (.xlsx)** to import a course file.
2. Search or filter the available courses, select the ones you want, then click **추가 ▼**.
3. In the selected-course table, check **★필수** for courses that must appear in every recommended timetable.
4. Choose the maximum number of credits and adjust day-off checkboxes and strategy order using **▲ 위로 / ▼ 아래로**.
5. Click **시간표 생성**, then select recommendation A–E to inspect its timetable.
6. Click a course cell to see the course details and alternatives.

When two mandatory courses overlap, the app displays a conflict warning and asks you to change the selection.

## Spreadsheet format

The current importer reads the **first worksheet** of an `.xlsx` file. It skips the first row and expects the following positions, rather than detecting column names automatically:

| Excel column | Expected value |
| --- | --- |
| A | Department / major |
| B | Academic year (number) |
| C | Course category, e.g. `전필`, `전선`, `교필`, `교선` |
| D | Course code |
| E | Course name |
| F | Credits (number) |
| G | Unused by the current parser |
| H | Instructor |
| I | Day, time and optionally room in the source timetable notation |

For column I, the parser recognizes strings with a Korean weekday and a range such as `월1-2(09:00-10:30)(101호)`. Its pattern is specific to the original course-list format; differently formatted exports may need editing before import. Rows missing a supported meeting time or numeric credit value are skipped.

No sample university course data is bundled with this repository. Use a spreadsheet whose contents you are authorized to access and share.

## How recommendations work

- The generator groups course options, then explores combinations using recursive backtracking.
- It checks overlapping time slots and the maximum-credit limit when including optional courses.
- It gives additional points based on selected strategies and their order, plus the number of courses and credits.
- It ranks generated candidates, filters schedules with substantial overlap, then shows at most five results.
- When inspecting a course, alternatives are selected from other course codes in the **same department and category**. These are suggestions, not guaranteed equivalents.

See [`TimetableApp.java`](./TimetableApp.java) for the complete GUI, parser and scheduling engine.

## Project layout

```text
timetable-genie/
├── TimetableApp.java   # Swing UI, XLSX reader, scheduling engine
├── README.md           # English
└── README.ko.md        # 한국어
```

## Known limitations

- Import is tailored to one spreadsheet layout and handles a single recognized meeting-time entry per row.
- The timetable grid displays Monday through Friday, 09:00–18:00. Classes outside that view may not appear on the grid as expected.
- Generation examines a capped set of combinations; the top five are **not a mathematical guarantee of a global optimum** for large inputs.
- Recommendations do not check university enrollment capacity, prerequisites, real-time registration results or academic policies.
- This is a desktop course project, not an official university integration or registration platform.

## Project background

The aim was to reduce the repeated manual work of comparing possible class schedules while practising Java GUI development, file parsing and a backtracking search algorithm. AI assistance used during portions of the original source-code development is noted in the source comments.
