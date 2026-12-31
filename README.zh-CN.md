<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Timetable Genie — University Timetable Generator (대학 시간표 자동 생성기)

**这是一个 Java Swing 桌面应用，读取大学开课列表电子表格（`.xlsx`），并根据你选择的课程和排课偏好，对最多五个课表候选项进行排序。개설 과목 엑셀에서 수강신청 시간표 후보를 조합·점수화해 추천하는 대학 시간표 생성기입니다.**

Timetable Genie 作为 Java Programming 课程项目开发。它用递归回溯探索课程组合，按你的偏好顺序（周一/周五无课、避开第 1 节课、专业必修或通识必修、最大学分）为每个有效课表打分，并以 A–E 显示排名靠前的结果。

它是选课前比较 시간표 的**规划工具**，不是自动选课服务。尽管偶尔被称作 "random recommender"，引擎是按分数对组合排序，而不是随机抽取。

<p>
  <img src="https://img.shields.io/badge/Java-Swing-E76F00?logo=openjdk&logoColor=white" alt="Java Swing">
  <img src="https://img.shields.io/badge/dependencies-none%20(JDK%20only)-2ea44f" alt="No external dependencies">
  <img src="https://img.shields.io/badge/input-.xlsx%20course%20list-217346" alt="Input: .xlsx course list">
  <img src="https://img.shields.io/badge/algorithm-backtracking%20%2B%20scoring-6f42c1" alt="Backtracking and scoring">
  <img src="https://img.shields.io/badge/type-course%20project-lightgrey" alt="Course project">
</p>

## 功能

| 方面 | 应用程序的作用 |
| --- | --- |
| 课程导入 | 使用基于 JDK 的 `java.util.zip` 和 `javax.xml.parsers` API 编写的解析器加载 `.xlsx` 课程列表 |
| 搜索与筛选 | 按课程名称搜索；按院系、年级（1–5）、课程类别（`전필`、`전선`、`교필`、`교선`）和学分筛选 |
| 必修课程 | 为所选课程标记 **★필수**，使其出现在每个候选项中；当两门必修课时间重叠时发出警告 |
| 偏好设置 | 设置最大学分（微调框，默认 18，范围 1–30）；勾选 **월요일 공강** / **금요일 공강**；用 **▲ 위로 / ▼ 아래로** 调整策略 **최대학점**、**1교시 배척**、**전필 우선**、**교필 우선** 的顺序 |
| 推荐 | 在后台线程中生成组合并打分，去掉近似重复的课表，列出最多五个候选项（A–E），并显示学分和分数 |
| 查看 | 绘制周一至周五网格（09:00–18:00）；点击课程单元格可查看详情，以及同一院系和类别的最多五个替代课程 |

## 工作原理

```mermaid
flowchart TD
    A["加载 .xlsx 课程列表"] --> B["解析第一个工作表<br/>(院系, 年级, 类别, 代码, 名称, 学分, 教师, 时间)"]
    B --> C["搜索并筛选课程"]
    C --> D["添加课程并标记 ★필수"]
    D --> E{"必修课程<br/>时间重叠?"}
    E -- 是 --> F["冲突警告,<br/>调整选择"]
    F --> D
    E -- 否 --> G["按院系、基础名称、星期、<br/>开始时间对可选课程分组"]
    G --> H["回溯 DFS<br/>(时间冲突或超过最大学分则跳过,<br/>达到 300 个候选项时停止)"]
    H --> I["按策略顺序、学分<br/>和课程数量打分"]
    I --> J["排序，去掉课程重合<br/>达到 80% 或以上的课表，保留前 5 个"]
    J --> K["在周网格上显示 A–E<br/>并附详情和替代课程"]
```

`Engine.calcScore` 的计分细节：

- 每个课表从 50 分开始。
- 每个策略的权重为 `(策略数量 − 位置) × 10`，因此排在更前面的策略权重更高。已勾选的无课日选项会放在已排序的策略列表之前。
- 没有在 09:00 或更早开始的课程的课表额外获得 5 分，再加上 `学分 × 3` 和 `课程数量 × 5`。
- 平局时先比较课程数量更多者，再比较学分更多者。
- 当较大课表中至少 80% 的课程具有相同的课程名称、星期和开始时间时，两个课表视为近似重复。

## 快速开始

**要求：** PATH 中可用的带有 `javac` 和 `java` 的 JDK，以及图形桌面。Swing、ZIP 和 XML 处理来自 JDK，因此不需要 Maven、Gradle 或外部库。

```bash
git clone https://github.com/homesweetlove/timetable-genie.git
cd timetable-genie
javac -encoding UTF-8 TimetableApp.java
java TimetableApp
```

### 使用方法

1. 点击 **엑셀 파일 불러오기 (.xlsx)** 导入课程文件。
2. 搜索或筛选课程列表，选择课程，然后点击 **추가 ▼**。
3. 在已选课程表中，为必须包含的课程勾选 **★필수**。
4. 设置最大学分，勾选周一/周五无课选项，并用 **▲ 위로 / ▼ 아래로** 重新排列策略。
5. 点击 **시간표 생성**，然后选择推荐 A–E 查看对应课表。
6. 点击课程单元格查看课程详情和替代课程。

## 电子表格格式

导入器读取第一个工作表（`xl/worksheets/sheet1.xml`，或它找到的第一个工作表条目）。它跳过第一行，并按固定列位置读取，而不是检测表头名称：

| Excel 列 | 预期值 |
| --- | --- |
| A | 院系 / 专业 |
| B | 年级（数字） |
| C | 课程类别，例如 `전필`、`전선`、`교필`、`교선` |
| D | 课程代码 |
| E | 课程名称 |
| F | 学分（数字） |
| G | 解析器不使用 |
| H | 授课教师 |
| I | 星期、时间以及可选的教室，例如 `월1-2(09:00-10:30)(101호)` |

I 列必须包含韩文星期，并在其后包含带括号的 `HH:MM-HH:MM` 时间范围。列数少于 9、学分无法读取或没有可识别上课时间的行会被跳过；院系单元格为空、重复表头或以 `*` 或 `2026` 开头的行也会被跳过。

仓库不附带示例课程数据。请使用你有权访问和分享的电子表格。

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 语言 | Java |
| UI | Java Swing (`JFrame`, `JTable`, `JList`, `JSpinner`)，系统外观 |
| 电子表格解析 | `java.util.zip.ZipFile` + `javax.xml.parsers` (DOM)，不使用 Apache POI |
| 排课 | 对分组后的课程班次进行递归回溯 (DFS)、加权计分、基于相似度的去重 |
| 构建 | 直接使用 `javac` / `java`，无构建工具 |

## 仓库结构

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

## 已知限制

- 导入针对一种电子表格布局，并且每行只读取一个可识别的上课时间。
- 网格显示周一至周五、09:00–18:00。周六课程可以被解析，但不会绘制在网格上；该时段之外的课程可能无法按预期显示。
- 搜索在 300 个候选课表后停止，因此对于大型输入，前五个结果并不能保证是全局最优。
- 替代课程仅共享院系和类别；并不保证它们是等价课程。
- 不检查选课容量、先修课程、实时选课结果和教务政策。
- 这是一个桌面课程项目，不是大学官方系统。

## 项目背景

该项目旨在减少反复手工比较可能课表的工作，同时练习 Java GUI 开发、电子表格解析和回溯搜索。源码注释标明了借助 AI 编写的部分。
