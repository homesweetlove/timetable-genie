<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Timetable Genie — University Timetable Generator (대학 시간표 자동 생성기)

**대학 개설 과목 스프레드시트(`.xlsx`)를 읽고, 선택한 과목과 일정 선호에 따라 최대 다섯 개의 시간표 후보를 순위화하는 Java Swing 데스크톱 앱입니다. 개설 과목 엑셀에서 수강신청 시간표 후보를 조합·점수화해 추천하는 대학 시간표 생성기입니다.**

Timetable Genie는 Java Programming 수업 프로젝트로 만들었습니다. 재귀 백트래킹으로 과목 조합을 탐색하고, 선호 순서(월요일/금요일 공강, 1교시 회피, 전공 필수 또는 교양 필수, 최대학점)에 따라 유효한 각 시간표에 점수를 매긴 뒤, 상위 결과를 A–E로 보여 줍니다.

수강신청 전에 시간표를 비교하기 위한 **계획 도구**이며, 자동 수강신청 서비스가 아닙니다. 가끔 "random recommender"라는 이름이 붙기도 하지만, 엔진은 무작위로 뽑지 않고 점수로 조합을 순위화합니다.

<p>
  <img src="https://img.shields.io/badge/Java-Swing-E76F00?logo=openjdk&logoColor=white" alt="Java Swing">
  <img src="https://img.shields.io/badge/dependencies-none%20(JDK%20only)-2ea44f" alt="No external dependencies">
  <img src="https://img.shields.io/badge/input-.xlsx%20course%20list-217346" alt="Input: .xlsx course list">
  <img src="https://img.shields.io/badge/algorithm-backtracking%20%2B%20scoring-6f42c1" alt="Backtracking and scoring">
  <img src="https://img.shields.io/badge/type-course%20project-lightgrey" alt="Course project">
</p>

## 기능

| 영역 | 애플리케이션이 하는 일 |
| --- | --- |
| 과목 가져오기 | JDK의 `java.util.zip` 및 `javax.xml.parsers` API로 작성한 파서로 `.xlsx` 강의 목록을 불러옵니다 |
| 검색 및 필터 | 과목명으로 검색하고, 학과, 학년(1–5), 이수 구분(`전필`, `전선`, `교필`, `교선`), 학점으로 필터합니다 |
| 필수 과목 | 선택한 과목에 **★필수**를 표시해 모든 후보에 포함되게 하고, 필수 과목 두 개의 시간이 겹치면 경고합니다 |
| 선호 조건 | 최대 수강 학점(스피너, 기본값 18, 범위 1–30)을 설정하고, **월요일 공강** / **금요일 공강**을 체크하며, **▲ 위로 / ▼ 아래로**로 **최대학점**, **1교시 배척**, **전필 우선**, **교필 우선** 전략 순서를 바꿉니다 |
| 추천 | 백그라운드 스레드에서 조합을 생성하고 점수를 매긴 뒤, 거의 같은 시간표를 제외하고 학점과 점수가 있는 후보를 최대 다섯 개(A–E) 나열합니다 |
| 검토 | 월–금 격자(09:00–18:00)를 그립니다. 과목 칸을 클릭하면 상세 정보와 같은 학과·이수 구분의 대체 과목을 최대 다섯 개 보여 줍니다 |

## 동작 방식

```mermaid
flowchart TD
    A[".xlsx 강의 목록 불러오기"] --> B["첫 번째 워크시트 파싱<br/>(학과, 학년, 이수 구분, 코드, 과목명, 학점, 교수, 시간)"]
    B --> C["과목 검색 및 필터"]
    C --> D["과목 추가 및 ★필수 표시"]
    D --> E{"필수 과목<br/>시간 겹침?"}
    E -- 예 --> F["충돌 경고,<br/>선택 조정"]
    F --> D
    E -- 아니요 --> G["선택 과목을 학과, 기본 과목명,<br/>요일, 시작 시각으로 그룹화"]
    G --> H["백트래킹 DFS<br/>(시간 충돌 또는 최대학점 초과 시 건너뜀,<br/>후보 300개에서 중단)"]
    H --> I["전략 순서, 학점,<br/>과목 수로 점수 계산"]
    I --> J["정렬 후 과목이 80% 이상<br/>겹치는 시간표 제외, 상위 5개 유지"]
    J --> K["주간 격자에 A–E 표시<br/>상세 정보와 대체 과목 포함"]
```

`Engine.calcScore`의 점수 계산 세부 사항:

- 모든 시간표는 50점에서 시작합니다.
- 각 전략의 가중치는 `(전략 수 − 위치) × 10`이므로, 위에 있는 전략이 더 크게 반영됩니다. 체크한 공강 옵션은 정렬된 전략 목록보다 앞에 놓입니다.
- 09:00 또는 그 이전에 시작하는 수업이 없는 시간표는 5점을 더 받고, 여기에 `학점 × 3`과 `과목 수 × 5`를 더합니다.
- 동점이면 과목 수가 많은 쪽, 그다음 학점이 많은 쪽을 앞에 둡니다.
- 더 큰 시간표의 80% 이상이 같은 과목명, 요일, 시작 시각을 공유하면 두 시간표를 거의 같은 것으로 봅니다.

## 빠른 시작

**요구 사항:** PATH에 `javac`와 `java`가 있는 JDK, 그리고 그래픽 데스크톱. Swing, ZIP, XML 처리는 JDK에서 제공되므로 Maven, Gradle, 외부 라이브러리는 필요하지 않습니다.

```bash
git clone https://github.com/homesweetlove/timetable-genie.git
cd timetable-genie
javac -encoding UTF-8 TimetableApp.java
java TimetableApp
```

### 사용 방법

1. **엑셀 파일 불러오기 (.xlsx)**를 클릭해 강의 파일을 가져옵니다.
2. 과목 목록을 검색하거나 필터하고 과목을 선택한 뒤 **추가 ▼**를 클릭합니다.
3. 선택된 과목 표에서 반드시 포함할 과목에 **★필수**를 체크합니다.
4. 최대 학점을 설정하고, 월요일/금요일 공강 상자를 선택한 뒤 **▲ 위로 / ▼ 아래로**로 전략 순서를 바꿉니다.
5. **시간표 생성**을 클릭한 다음 추천 A–E를 골라 해당 시간표를 봅니다.
6. 과목 칸을 클릭하면 과목 상세 정보와 대체 과목을 확인할 수 있습니다.

## 스프레드시트 형식

가져오기는 첫 번째 워크시트(`xl/worksheets/sheet1.xml`, 또는 처음 찾은 시트 항목)를 읽습니다. 첫 행을 건너뛰고, 헤더 이름을 찾지 않고 고정된 열 위치를 읽습니다.

| Excel 열 | 기대하는 값 |
| --- | --- |
| A | 학과 / 전공 |
| B | 학년 (숫자) |
| C | 이수 구분, 예: `전필`, `전선`, `교필`, `교선` |
| D | 과목 코드 |
| E | 과목명 |
| F | 학점 (숫자) |
| G | 파서가 사용하지 않음 |
| H | 담당 교수 |
| I | 요일, 시간, 선택적으로 강의실, 예: `월1-2(09:00-10:30)(101호)` |

I열에는 한국어 요일이 있어야 하고, 그 뒤에 괄호로 둘러싼 `HH:MM-HH:MM` 범위가 있어야 합니다. 열이 9개 미만이거나, 학점을 읽을 수 없거나, 인식 가능한 수업 시간이 없는 행은 건너뛰며, 학과 칸이 비어 있거나 헤더를 반복하거나 `*` 또는 `2026`으로 시작하는 행도 건너뜁니다.

샘플 강의 데이터는 포함되어 있지 않습니다. 접근하고 공유할 권한이 있는 스프레드시트를 사용하세요.

## 기술 스택

| 계층 | 기술 |
| --- | --- |
| 언어 | Java |
| UI | Java Swing (`JFrame`, `JTable`, `JList`, `JSpinner`), 시스템 look and feel |
| 스프레드시트 파싱 | `java.util.zip.ZipFile` + `javax.xml.parsers` (DOM), Apache POI 없음 |
| 일정 생성 | 그룹화된 분반에 대한 재귀 백트래킹(DFS), 가중 점수, 유사도 기반 중복 제거 |
| 빌드 | `javac` / `java`를 직접 사용, 빌드 도구 없음 |

## 저장소 구조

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

## 알려진 제한

- 가져오기는 하나의 스프레드시트 레이아웃을 대상으로 하며, 행마다 인식된 수업 시간 하나만 읽습니다.
- 격자는 월요일–금요일, 09:00–18:00을 보여 줍니다. 토요일 수업은 파싱될 수 있지만 격자에는 그려지지 않으며, 해당 시간 밖의 수업은 기대한 대로 나타나지 않을 수 있습니다.
- 검색은 후보 시간표 300개 이후 중단되므로, 큰 입력에서 상위 다섯 개가 전역 최적임을 보장하지 않습니다.
- 대체 과목은 학과와 이수 구분만 같으며, 동등한 과목임을 보장하지 않습니다.
- 수강 정원, 선수 과목, 실시간 수강신청 결과, 학사 규정은 확인하지 않습니다.
- 데스크톱 수업 프로젝트이며, 공식 대학 시스템이 아닙니다.

## 프로젝트 배경

이 프로젝트는 Java GUI 개발, 스프레드시트 파싱, 백트래킹 탐색을 연습하면서 가능한 수업 시간표를 반복해서 직접 비교하는 작업을 줄이기 위해 시작했습니다. 소스 주석은 AI의 도움을 받아 작성한 부분을 표시합니다.
