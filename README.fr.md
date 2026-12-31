<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

# Timetable Genie — University Timetable Generator (대학 시간표 자동 생성기)

**Une application de bureau Java Swing qui lit un tableur de liste de cours universitaires (`.xlsx`) et classe jusqu'à cinq candidats d'emploi du temps à partir des cours et des préférences de planification que vous choisissez. 개설 과목 엑셀에서 수강신청 시간표 후보를 조합·점수화해 추천하는 대학 시간표 생성기입니다.**

Timetable Genie a été réalisé comme projet du cours Java Programming. Il explore les combinaisons de cours par backtracking récursif, attribue un score à chaque emploi du temps valide selon votre ordre de préférences (lundi/vendredi libres, éviter les cours de première heure, cours obligatoires de majeure ou de formation générale, crédits maximum) et affiche les meilleurs résultats sous la forme A–E.

C'est un **outil de planification** pour comparer les 시간표 avant l'inscription aux cours, et non un service d'inscription automatique. Malgré l'étiquette occasionnelle de "random recommender", le moteur classe les combinaisons par score au lieu de les tirer au hasard.

<p>
  <img src="https://img.shields.io/badge/Java-Swing-E76F00?logo=openjdk&logoColor=white" alt="Java Swing">
  <img src="https://img.shields.io/badge/dependencies-none%20(JDK%20only)-2ea44f" alt="No external dependencies">
  <img src="https://img.shields.io/badge/input-.xlsx%20course%20list-217346" alt="Input: .xlsx course list">
  <img src="https://img.shields.io/badge/algorithm-backtracking%20%2B%20scoring-6f42c1" alt="Backtracking and scoring">
  <img src="https://img.shields.io/badge/type-course%20project-lightgrey" alt="Course project">
</p>

## Fonctionnalités

| Domaine | Ce que fait l'application |
| --- | --- |
| Import des cours | Charge une liste de cours `.xlsx` avec un analyseur écrit sur les API `java.util.zip` et `javax.xml.parsers` du JDK |
| Recherche et filtres | Recherche par nom de cours ; filtre par département, année universitaire (1–5), catégorie de cours (`전필`, `전선`, `교필`, `교선`) et crédits |
| Cours obligatoires | Marque les cours sélectionnés avec **★필수** afin qu'ils apparaissent dans chaque candidat, et avertit lorsque deux cours obligatoires se chevauchent |
| Préférences | Définit une charge maximale de crédits (sélecteur, valeur par défaut 18, plage 1–30) ; coche **월요일 공강** / **금요일 공강** ; ordonne les stratégies **최대학점**, **1교시 배척**, **전필 우선**, **교필 우선** avec **▲ 위로 / ▼ 아래로** |
| Recommandations | Génère les combinaisons dans un thread d'arrière-plan, les note, écarte les emplois du temps quasi identiques et liste jusqu'à cinq candidats (A–E) avec crédits et score |
| Consultation | Dessine une grille lundi–vendredi (09:00–18:00) ; un clic sur une cellule de cours affiche ses détails et jusqu'à cinq alternatives du même département et de la même catégorie |

## Fonctionnement

```mermaid
flowchart TD
    A["Charger la liste de cours .xlsx"] --> B["Analyser la première feuille<br/>(département, année, catégorie, code, nom, crédits, enseignant, horaire)"]
    B --> C["Rechercher et filtrer les cours"]
    C --> D["Ajouter des cours et marquer ★필수"]
    D --> E{"Les cours obligatoires<br/>se chevauchent-ils ?"}
    E -- oui --> F["Avertissement de conflit,<br/>ajuster la sélection"]
    F --> D
    E -- non --> G["Grouper les cours optionnels par<br/>département, nom de base, jour, heure de début"]
    G --> H["DFS avec backtracking<br/>(ignorer en cas de conflit horaire ou de dépassement des crédits max,<br/>arrêt à 300 candidats)"]
    H --> I["Noter selon l'ordre des stratégies,<br/>les crédits et le nombre de cours"]
    I --> J["Trier, écarter les emplois du temps partageant<br/>80% ou plus des cours, conserver le top 5"]
    J --> K["Afficher A–E sur la grille hebdomadaire<br/>avec détails et alternatives"]
```

Détails de notation de `Engine.calcScore` :

- Chaque emploi du temps commence à 50 points.
- Chaque stratégie reçoit un poids de `(nombre de stratégies − position) × 10`, de sorte que les stratégies placées plus haut comptent davantage. Les options de jour libre cochées sont placées avant la liste ordonnée des stratégies.
- Un emploi du temps sans cours commençant à 09:00 ou plus tôt reçoit 5 points supplémentaires, plus `crédits × 3` et `nombre de cours × 5`.
- Les égalités sont départagées par un plus grand nombre de cours, puis par un plus grand nombre de crédits.
- Deux emplois du temps sont considérés comme quasi identiques lorsqu'au moins 80% du plus grand partage le même nom de cours, le même jour et la même heure de début.

## Démarrage rapide

**Prérequis :** un JDK avec `javac` et `java` dans le PATH, et un bureau graphique. Swing, ZIP et le traitement XML proviennent du JDK, donc Maven, Gradle ou des bibliothèques externes ne sont pas nécessaires.

```bash
git clone https://github.com/homesweetlove/timetable-genie.git
cd timetable-genie
javac -encoding UTF-8 TimetableApp.java
java TimetableApp
```

### Utilisation

1. Cliquez sur **엑셀 파일 불러오기 (.xlsx)** pour importer un fichier de cours.
2. Recherchez ou filtrez la liste de cours, sélectionnez des cours, puis cliquez sur **추가 ▼**.
3. Dans le tableau des cours sélectionnés, cochez **★필수** pour les cours qui doivent être inclus.
4. Définissez le maximum de crédits, cochez les cases de jour libre lundi/vendredi, et réordonnez les stratégies avec **▲ 위로 / ▼ 아래로**.
5. Cliquez sur **시간표 생성**, puis choisissez la recommandation A–E pour afficher son emploi du temps.
6. Cliquez sur une cellule de cours pour voir les détails du cours et les cours alternatifs.

## Format du tableur

L'importeur lit la première feuille (`xl/worksheets/sheet1.xml`, ou la première entrée de feuille qu'il trouve). Il ignore la première ligne et lit des positions de colonnes fixes au lieu de détecter les noms d'en-tête :

| Colonne Excel | Valeur attendue |
| --- | --- |
| A | Département / majeure |
| B | Année universitaire (nombre) |
| C | Catégorie de cours, p. ex. `전필`, `전선`, `교필`, `교선` |
| D | Code du cours |
| E | Nom du cours |
| F | Crédits (nombre) |
| G | Non utilisé par l'analyseur |
| H | Enseignant |
| I | Jour, horaire et éventuellement salle, p. ex. `월1-2(09:00-10:30)(101호)` |

La colonne I doit contenir un jour de la semaine en coréen suivi plus loin d'une plage `HH:MM-HH:MM` entre parenthèses. Les lignes avec moins de 9 colonnes, une valeur de crédits illisible ou aucun horaire de cours reconnaissable sont ignorées, de même que les lignes dont la cellule de département est vide, répète l'en-tête, ou commence par `*` ou `2026`.

Aucune donnée de cours d'exemple n'est fournie. Utilisez un tableur auquel vous êtes autorisé à accéder et que vous êtes autorisé à partager.

## Stack technique

| Couche | Technologie |
| --- | --- |
| Langage | Java |
| UI | Java Swing (`JFrame`, `JTable`, `JList`, `JSpinner`), apparence système |
| Analyse de tableur | `java.util.zip.ZipFile` + `javax.xml.parsers` (DOM), sans Apache POI |
| Planification | Backtracking récursif (DFS) sur des sections de cours groupées, notation pondérée, déduplication fondée sur la similarité |
| Build | `javac` / `java` directement, sans outil de build |

## Structure du dépôt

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

## Limitations connues

- L'import cible une seule disposition de tableur et lit un seul horaire de cours reconnu par ligne.
- La grille affiche lundi–vendredi, 09:00–18:00. Les cours du samedi peuvent être analysés, mais ils ne sont pas dessinés sur la grille, et les cours en dehors de ces heures peuvent ne pas apparaître comme prévu.
- La recherche s'arrête après 300 emplois du temps candidats, donc les cinq premiers ne constituent pas un optimum global garanti pour de grandes entrées.
- Les cours alternatifs partagent seulement le département et la catégorie ; ils ne sont pas des équivalents garantis.
- La capacité d'inscription, les prérequis, les résultats d'inscription en temps réel et les politiques académiques ne sont pas vérifiés.
- Il s'agit d'un projet de cours de bureau, et non d'un système universitaire officiel.

## Contexte du projet

Le projet visait à réduire le travail manuel répété de comparaison des emplois du temps possibles tout en pratiquant le développement d'interfaces Java, l'analyse de tableurs et la recherche par backtracking. Les commentaires du code source indiquent les parties rédigées avec l'aide de l'IA.
