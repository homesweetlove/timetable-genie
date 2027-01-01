<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# Timetable Genie — University Timetable Generator (대학 시간표 자동 생성기)

**Una aplicación de escritorio en Java Swing que lee una hoja de cálculo con la lista de cursos universitarios (`.xlsx`) y clasifica hasta cinco candidatos de horario a partir de los cursos y las preferencias de programación que elijas. 개설 과목 엑셀에서 수강신청 시간표 후보를 조합·점수화해 추천하는 대학 시간표 생성기입니다.**

Timetable Genie se creó como proyecto de la asignatura Java Programming. Explora combinaciones de cursos con backtracking recursivo, puntúa cada horario válido según tu orden de preferencias (lunes/viernes libres, evitar las clases de primera hora, cursos obligatorios de especialidad o de formación general, máximo de créditos) y muestra los mejores resultados como A–E.

Es una **herramienta de planificación** para comparar 시간표 antes de la matrícula, no un servicio de matrícula automática. Pese a la etiqueta ocasional de "random recommender", el motor clasifica las combinaciones por puntuación en lugar de elegirlas al azar.

<p>
  <img src="https://img.shields.io/badge/Java-Swing-E76F00?logo=openjdk&logoColor=white" alt="Java Swing">
  <img src="https://img.shields.io/badge/dependencies-none%20(JDK%20only)-2ea44f" alt="No external dependencies">
  <img src="https://img.shields.io/badge/input-.xlsx%20course%20list-217346" alt="Input: .xlsx course list">
  <img src="https://img.shields.io/badge/algorithm-backtracking%20%2B%20scoring-6f42c1" alt="Backtracking and scoring">
  <img src="https://img.shields.io/badge/type-course%20project-lightgrey" alt="Course project">
</p>

## Funciones

| Área | Qué hace la aplicación |
| --- | --- |
| Importación de cursos | Carga una lista de cursos `.xlsx` con un analizador escrito sobre las API `java.util.zip` y `javax.xml.parsers` del JDK |
| Búsqueda y filtros | Busca por nombre del curso; filtra por departamento, año académico (1–5), categoría del curso (`전필`, `전선`, `교필`, `교선`) y créditos |
| Cursos obligatorios | Marca los cursos seleccionados con **★필수** para que aparezcan en cada candidato, y avisa cuando dos cursos obligatorios se solapan |
| Preferencias | Establece una carga máxima de créditos (control numérico, valor predeterminado 18, rango 1–30); marca **월요일 공강** / **금요일 공강**; ordena las estrategias **최대학점**, **1교시 배척**, **전필 우선**, **교필 우선** con **▲ 위로 / ▼ 아래로** |
| Recomendaciones | Genera combinaciones en un hilo en segundo plano, las puntúa, descarta horarios casi duplicados y lista hasta cinco candidatos (A–E) con créditos y puntuación |
| Revisión | Dibuja una cuadrícula de lunes a viernes (09:00–18:00); al hacer clic en una celda de curso muestra sus detalles y hasta cinco alternativas del mismo departamento y categoría |

## Cómo funciona

```mermaid
flowchart TD
    A["Cargar lista de cursos .xlsx"] --> B["Analizar la primera hoja<br/>(departamento, año, categoría, código, nombre, créditos, profesor, hora)"]
    B --> C["Buscar y filtrar cursos"]
    C --> D["Añadir cursos y marcar ★필수"]
    D --> E{"¿Los cursos obligatorios<br/>se solapan?"}
    E -- sí --> F["Aviso de conflicto,<br/>ajustar la selección"]
    F --> D
    E -- no --> G["Agrupar cursos opcionales por<br/>departamento, nombre base, día, hora de inicio"]
    G --> H["DFS con backtracking<br/>(omitir si hay conflicto de hora o se supera el máximo de créditos,<br/>detenerse en 300 candidatos)"]
    H --> I["Puntuar por orden de estrategia,<br/>créditos y número de cursos"]
    I --> J["Ordenar, descartar horarios que compartan<br/>el 80% o más de los cursos, conservar los 5 mejores"]
    J --> K["Mostrar A–E en la cuadrícula semanal<br/>con detalles y alternativas"]
```

Detalles de puntuación de `Engine.calcScore`:

- Cada horario empieza en 50 puntos.
- Cada estrategia recibe un peso de `(número de estrategias − posición) × 10`, de modo que las estrategias situadas más arriba cuentan más. Las opciones de día libre marcadas se colocan delante de la lista ordenada de estrategias.
- Un horario sin ninguna clase que empiece a las 09:00 o antes recibe 5 puntos extra, más `créditos × 3` y `número de cursos × 5`.
- Los empates se resuelven por más cursos y, después, por más créditos.
- Dos horarios se consideran casi duplicados cuando al menos el 80% del mayor comparte el mismo nombre de curso, día y hora de inicio.

## Inicio rápido

**Requisitos:** un JDK con `javac` y `java` en el PATH, y un escritorio gráfico. Swing, ZIP y el manejo de XML proceden del JDK, así que no se necesitan Maven, Gradle ni bibliotecas externas.

```bash
git clone https://github.com/homesweetlove/timetable-genie.git
cd timetable-genie
javac -encoding UTF-8 TimetableApp.java
java TimetableApp
```

### Uso

1. Haz clic en **엑셀 파일 불러오기 (.xlsx)** para importar un archivo de cursos.
2. Busca o filtra la lista de cursos, selecciona cursos y luego haz clic en **추가 ▼**.
3. En la tabla de cursos seleccionados, marca **★필수** en los cursos que deben incluirse.
4. Establece el máximo de créditos, marca las casillas de día libre de lunes/viernes y reordena las estrategias con **▲ 위로 / ▼ 아래로**.
5. Haz clic en **시간표 생성** y elige la recomendación A–E para ver su horario.
6. Haz clic en una celda de curso para ver los detalles del curso y los cursos alternativos.

## Formato de la hoja de cálculo

El importador lee la primera hoja (`xl/worksheets/sheet1.xml`, o la primera entrada de hoja que encuentre). Omite la primera fila y lee posiciones de columna fijas en lugar de detectar nombres de encabezado:

| Columna de Excel | Valor esperado |
| --- | --- |
| A | Departamento / especialidad |
| B | Año académico (número) |
| C | Categoría del curso, p. ej. `전필`, `전선`, `교필`, `교선` |
| D | Código del curso |
| E | Nombre del curso |
| F | Créditos (número) |
| G | No usado por el analizador |
| H | Profesor |
| I | Día, hora y, opcionalmente, aula, p. ej. `월1-2(09:00-10:30)(101호)` |

La columna I debe contener un día de la semana en coreano seguido más adelante de un intervalo `HH:MM-HH:MM` entre paréntesis. Se omiten las filas con menos de 9 columnas, un valor de créditos ilegible o ninguna hora de clase reconocible, así como las filas cuya celda de departamento esté vacía, repita el encabezado o empiece por `*` o `2026`.

No se incluye ningún dato de cursos de ejemplo. Usa una hoja de cálculo a la que tengas autorización para acceder y compartir.

## Stack tecnológico

| Capa | Tecnología |
| --- | --- |
| Lenguaje | Java |
| UI | Java Swing (`JFrame`, `JTable`, `JList`, `JSpinner`), aspecto del sistema |
| Análisis de hojas de cálculo | `java.util.zip.ZipFile` + `javax.xml.parsers` (DOM), sin Apache POI |
| Programación de horarios | Backtracking recursivo (DFS) sobre secciones de curso agrupadas, puntuación ponderada, eliminación de duplicados basada en similitud |
| Compilación | `javac` / `java` directamente, sin herramienta de compilación |

## Estructura del repositorio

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

## Limitaciones conocidas

- La importación se dirige a un único diseño de hoja de cálculo y lee una sola hora de clase reconocida por fila.
- La cuadrícula muestra de lunes a viernes, 09:00–18:00. Las clases del sábado se pueden analizar, pero no se dibujan en la cuadrícula, y las clases fuera de ese horario pueden no aparecer como se espera.
- La búsqueda se detiene después de 300 horarios candidatos, por lo que los cinco mejores no son un óptimo global garantizado para entradas grandes.
- Los cursos alternativos solo comparten el departamento y la categoría; no se garantiza que sean equivalentes.
- No se comprueban el cupo de matrícula, los prerrequisitos, los resultados de matrícula en tiempo real ni las políticas académicas.
- Es un proyecto de curso de escritorio, no un sistema universitario oficial.

## Antecedentes del proyecto

El proyecto se planteó para reducir el trabajo manual repetido de comparar posibles horarios de clase mientras se practicaba el desarrollo de GUI en Java, el análisis de hojas de cálculo y la búsqueda con backtracking. Los comentarios del código fuente marcan las partes escritas con ayuda de IA.
