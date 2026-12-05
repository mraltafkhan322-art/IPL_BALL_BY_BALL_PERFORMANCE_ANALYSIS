# IPL Ball-by-Ball Performance Analysis

An Excel-based cricket analytics project exploring **Indian Premier League (IPL) player performance, batting and bowling trends, and venue characteristics** across the **2021–2026 seasons**. The project uses cleaned ball-by-ball data, the Excel Data Model / Power Pivot, and DAX measures to support analysis through batting, bowling, and venue dashboards.

> **Project focus:** transform delivery-level IPL records into meaningful performance indicators and interactive views for players, teams, match phases, and venues.

## Quick links

- [Repository](https://github.com/mraltafkhan322-art/IPL_BALL_BY_BALL_PERFORMANCE_ANALYSIS)
- [Raw data workbook](Raw_Data/project_raw_data_file/deliveries_raw_data.xlxs.xlsx)
- [Cleaned data workbook](Clean_Data/project_clean_data_file/deleveries_clean_data.xlxs.xlsx)
- [Excel analysis workbook](Analysis/Project_excel_file/deliveries.xlsx)
- [PDF project report](result/IPL_Data_Analytics_Altaf_Khan_Dark.pdf)
- [PowerPoint presentation](result/IPL_Data_Analytics_Altaf_Khan_Dark.pptx)
- [Dashboard screenshots folder](result/screeshots/)
- [Author's GitHub profile](https://github.com/mraltafkhan322-art)

## Table of contents

- [Project overview](#project-overview)
- [Objectives](#objectives)
- [Tools and techniques](#tools-and-techniques)
- [Repository structure](#repository-structure)
- [Data preparation and modeling](#data-preparation-and-modeling)
- [Metrics and analysis](#metrics-and-analysis)
- [Dashboard guide](#dashboard-guide)
- [Selected insights](#selected-insights)
- [How to use the files](#how-to-use-the-files)
- [Project workflow](#project-workflow)
- [Data validation notes](#data-validation-notes)
- [Limitations and future improvements](#limitations-and-future-improvements)
- [Dataset attribution](#dataset-attribution)
- [License and reuse](#license-and-reuse)
- [Author](#author)

## Project overview

This project analyzes IPL ball-by-ball delivery data for the seasons **2021 through 2026**. It explores player performance at delivery level rather than focusing only on match results. The analysis is organized around three areas:

1. **Batting performance** — run scoring, boundary contribution, strike rate, and phase-wise scoring.
2. **Bowling performance** — wickets, economy rate, bowling strike rate, legal deliveries, and phase-wise wicket contribution.
3. **Venue analysis** — scoring and wicket patterns across venues, including comparisons involving selected teams.

The repository contains raw and cleaned data workbooks, a main Excel analysis workbook, dashboard screenshots, and exported presentation/report files. The Excel workbook is the central analysis deliverable.

## Objectives

- Explore player-level batting and bowling performance across IPL seasons.
- Identify leading run scorers, boundary hitters, and wicket takers.
- Compare batting and bowling indicators across match phases.
- Understand how scoring and wicket patterns vary by venue.
- Compare selected teams using the Team 1 and Team 2 filters.
- Demonstrate a spreadsheet-based analytics workflow using data preparation, the Excel Data Model, Power Pivot, and DAX measures.

## Tools and techniques

| Tool / technique | Role in the project |
| --- | --- |
| Microsoft Excel | Workbook-based data exploration, analysis, and dashboard presentation |
| Power Pivot / Excel Data Model | Data modeling and measure-based analysis |
| DAX measures | Reusable calculations, including strike rate, economy rate, and total legal balls |
| Pivot Tables / Pivot Charts | Summarizing and presenting performance patterns |
| Calculated columns | Adding analysis-oriented fields during data preparation |
| Dashboard filters / slicers | Exploring results by season, phase, and team selection |

The project details provided for this README confirm the use of Power Pivot / the Data Model and DAX measures. Power Query, SQL, Python, and other technologies are not listed because their use has not been confirmed.

## Repository structure

The file and folder names below are preserved as they currently appear in the repository so that the relative links resolve correctly.

```text
IPL_BALL_BY_BALL_PERFORMANCE_ANALYSIS/
├── Analysis/
│   └── Project_excel_file/
│       └── deliveries.xlsx
├── Clean_Data/
│   └── project_clean_data_file/
│       └── deleveries_clean_data.xlxs.xlsx
├── Raw_Data/
│   └── project_raw_data_file/
│       └── deliveries_raw_data.xlxs.xlsx
├── result/
│   ├── IPL_Data_Analytics_Altaf_Khan_Dark.pdf
│   ├── IPL_Data_Analytics_Altaf_Khan_Dark.pptx
│   └── screeshots/
│       ├── Bowler economy rate.png
│       ├── Bowler strike rate.png
│       ├── High scoring venue.png
│       ├── High wicket taking venue.png
│       ├── IPL batting analysis dashboard.png
│       ├── IPL bowling analysis dashboard.png
│       ├── IPL venue analysis dashboard.png
│       ├── Phase wise runs and run rate.png
│       ├── Runs and bowling trend.png
│       ├── Top batters by run.png
│       ├── Top batters by strike rate.png
│       ├── Top boundary hitters.png
│       └── Top wicket takers.png
└── README.md
```

### Main project files

| File / folder | Description |
| --- | --- |
| [Raw data](Raw_Data/) | Original ball-by-ball data workbook obtained from Kaggle |
| [Clean data](Clean_Data/) | Processed workbook with standardized team and venue names and calculated columns |
| [Analysis workbook](Analysis/Project_excel_file/deliveries.xlsx) | Main Excel analysis workbook containing the Data Model, DAX measures, and dashboard analysis |
| [PDF report](result/IPL_Data_Analytics_Altaf_Khan_Dark.pdf) | PDF export of the project report/presentation |
| [PowerPoint](result/IPL_Data_Analytics_Altaf_Khan_Dark.pptx) | Presentation version of the project |
| [Screenshots](result/screeshots/) | Individual dashboard and chart images |

## Data preparation and modeling

The project follows a raw-to-clean-to-analysis workflow.

### Data source and coverage

- **Source platform:** Kaggle.
- **Season coverage stated for this project:** 2021–2026.
- **Data granularity:** ball-by-ball delivery records.

The exact Kaggle dataset title, publisher, and dataset-page URL were not supplied when this README was prepared. The following link opens a Kaggle search for IPL ball-by-ball datasets; it is a discovery link, not confirmation of the exact source dataset:

[Kaggle — search IPL ball-by-ball delivery datasets](https://www.kaggle.com/datasets?search=IPL%20ball%20by%20ball%20deliveries)

### Confirmed preparation steps

- Correcting / standardizing **team names**.
- Correcting / standardizing **venue names**.
- Creating **calculated columns** to support analysis.
- Using the **predefined phase column** available in the dataset.

The match-phase classification is based on a predefined source-data column. This README therefore does not impose new over boundaries or assume that the phases were manually derived in Excel.

### Data model and DAX

The cleaned data is used with **Power Pivot / the Excel Data Model**. DAX measures are used for key calculations, including:

- **Batting strike rate**
- **Bowling economy rate**
- **Total legal balls**

Measures allow calculations to respond to the selected dashboard filters. Exact DAX expressions and source-column names are workbook-specific and are not reproduced here without inspecting the formulas in the workbook.

## Metrics and analysis

| Metric | What it describes |
| --- | --- |
| Runs scored | Batting run contribution |
| Fours and sixes | Boundary-scoring contribution |
| Batting strike rate | Runs scored per 100 balls faced |
| Wickets | Wickets credited in the bowling analysis, subject to the workbook's dismissal rules |
| Economy rate | Runs conceded per six legal balls |
| Bowling strike rate | Legal balls per wicket |
| Total legal balls | Count of valid deliveries used for bowling workload and rate calculations |
| Phase-wise runs / run rate | Scoring contribution and scoring speed across the dataset's predefined phases |
| Phase-wise wickets | Wicket contribution across the predefined phases |
| Venue runs / wickets | Aggregate scoring and wicket patterns by ground |
| Average runs per match | Average aggregate runs associated with a venue or selected analysis context |

**Calculation note:** these are plain-language descriptions. The exact treatment of wides, no-balls, byes, leg-byes, penalty runs, and dismissal types should be confirmed from the measure definitions in the Excel Data Model.

## Dashboard guide

The project contains three principal dashboard views. The embedded images below are linked to the screenshot files stored in this repository.

### 1. Batting analysis dashboard

The batting dashboard focuses on run production and scoring efficiency. It includes headline batting indicators, leading run scorers, strike-rate comparisons, boundary hitting, and phase-wise scoring.

**Filters visible in the dashboard:** season and phase.

![IPL batting analysis dashboard](result/screeshots/IPL%20batting%20analysis%20dashboard.png)

Related charts:

- [Top batters by runs](result/screeshots/Top%20batters%20by%20run.png)
- [Top batters by strike rate](result/screeshots/Top%20batters%20by%20strike%20rate.png)
- [Top boundary hitters](result/screeshots/Top%20boundary%20hitters.png)
- [Phase-wise runs and run rate](result/screeshots/Phase%20wise%20runs%20and%20run%20rate.png)

### 2. Bowling analysis dashboard

The bowling dashboard examines wicket-taking and run-prevention performance. It presents wicket totals, leading wicket takers, economy-rate comparisons, bowling strike-rate comparisons, and phase-wise wickets.

**Filters visible in the dashboard:** season and phase.

![IPL bowling analysis dashboard](result/screeshots/IPL%20bowling%20analysis%20dashboard.png)

Related charts:

- [Top wicket takers](result/screeshots/Top%20wicket%20takers.png)
- [Bowler economy rate](result/screeshots/Bowler%20economy%20rate.png)
- [Bowler strike rate](result/screeshots/Bowler%20strike%20rate.png)

### 3. Venue analysis dashboard

The venue dashboard compares scoring and wicket patterns across grounds. It includes high-scoring venues, high wicket-taking venues, average runs per match, and season-wise run/bowling trends.

The **Team 1 and Team 2** selections are intended to compare two selected teams within the dashboard's analysis context. A season filter is also visible.

![IPL venue analysis dashboard](result/screeshots/IPL%20venue%20analysis%20dashboard.png)

Related charts:

- [High-scoring venues](result/screeshots/High%20scoring%20venue.png)
- [High wicket-taking venues](result/screeshots/High%20wicket%20taking%20venue.png)
- [Runs and bowling trend](result/screeshots/Runs%20and%20bowling%20trend.png)

## Selected insights

The following figures are transcribed from the available dashboard screenshots. They are **dashboard snapshot values**, not a fresh recalculation from the underlying workbook, and may change with slicer selections or later workbook corrections.

### Batting snapshot

- Total runs KPI: **148,673**
- Matches shown: **427**
- Fours: **12,502**
- Sixes: **6,859**

Top batters by runs in the displayed chart:

| Batter | Runs |
| --- | ---: |
| Shubman Gill | 3,659 |
| V. Kohli | 3,458 |
| KL Rahul | 3,175 |
| JC Buttler | 2,932 |
| RD Gaikwad | 2,635 |

### Bowling snapshot

- Wickets KPI: **4,871**
- Matches shown: **427**
- Runs conceded: **146,447**
- Overs shown: **16,270**

Top wicket takers in the displayed chart:

| Bowler | Wickets |
| --- | ---: |
| YS Chahal | 112 |
| HV Patel | 105 |
| Rashid Khan | 104 |
| Arshdeep Singh | 99 |
| CV Varun | 93 |

### Venue snapshot

- Matches shown: **427**
- Total runs KPI: **148,673**
- Wickets KPI: **4,871**
- Average runs per match displayed: **348.08**

The venue chart highlights Wankhede Stadium, Narendra Modi Stadium, MA Chidambaram Stadium, Arun Jaitley Stadium, and Eden Gardens among the leading venues by aggregate runs in the displayed analysis.

## How to use the files

1. Open the [raw workbook](Raw_Data/project_raw_data_file/deliveries_raw_data.xlxs.xlsx) to view the source data included in the repository.
2. Open the [cleaned workbook](Clean_Data/project_clean_data_file/deleveries_clean_data.xlxs.xlsx) to review the prepared data.
3. Open the [main analysis workbook](Analysis/Project_excel_file/deliveries.xlsx) in a desktop version of Microsoft Excel.
4. Enable workbook content only when you trust the file and your Excel security settings permit it. If prompted, refresh the Data Model or PivotTables to update the analysis.
5. Use dashboard filters to explore seasons and phases; use the Team 1 and Team 2 selections on the venue dashboard for team comparison.
6. Refer to the [PDF report](result/IPL_Data_Analytics_Altaf_Khan_Dark.pdf) or [PowerPoint presentation](result/IPL_Data_Analytics_Altaf_Khan_Dark.pptx) for exported project outputs.

**Compatibility:** interactive Data Model / Power Pivot features are intended for Microsoft Excel desktop. Browser-based spreadsheet previews and some non-Excel applications may not display all measures, relationships, slicers, and PivotChart interactions as intended.

## Project workflow

The workflow below represents the raw-to-clean-to-analysis process and the deliverables in this repository.

```mermaid
flowchart TD
    A["Kaggle ball-by-ball dataset<br/>IPL seasons 2021–2026"] --> B["Raw data workbook<br/>Raw_Data/"]
    B --> C["Data preparation<br/>standardize team and venue names<br/>create calculated columns"]
    C --> D["Cleaned data workbook<br/>Clean_Data/"]
    D --> E["Excel analysis workbook"]
    E --> F["Power Pivot / Excel Data Model"]
    F --> G["DAX measures<br/>strike rate · economy rate<br/>total legal balls"]
    G --> H["Interactive analysis"]
    H --> I["Batting dashboard"]
    H --> J["Bowling dashboard"]
    H --> K["Venue dashboard"]
    I --> L["Screenshots · PDF · PowerPoint"]
    J --> L
    K --> L
```

### Dashboard analysis map

```mermaid
flowchart LR
    M["Excel Data Model"] --> B["Batting analysis"]
    M --> C["Bowling analysis"]
    M --> V["Venue analysis"]
    B --> B1["Runs · boundaries<br/>strike rate · phases"]
    C --> C1["Wickets · economy<br/>bowling strike rate · legal balls"]
    V --> V1["Venue runs · wickets<br/>average runs · team comparison"]
    B1 --> F["Season / phase filters"]
    C1 --> F
    V1 --> T["Team 1 / Team 2 comparison"]
```

## Data validation notes

A review of the dashboard screenshots surfaced figures that should be reconciled in the workbook before totals from every visual are treated as one fully consistent set:

1. **Runs:** the batting and venue KPI shows **148,673** total runs, while the phase-wise runs visible in the batting dashboard add up to **148,629** — a difference of **44 runs**. The venue average of **348.08** across 427 matches corresponds approximately to 148,629 ÷ 427, rather than 148,673 ÷ 427.
2. **Wickets:** the bowling and venue KPI shows **4,871** wickets, while the annual trend values visible in the screenshot add up to **4,873** — a difference of **2 wickets**.

These differences may arise from filter context, different aggregation rules, phase assignment, or measure logic. The underlying workbook measures and source rows should be checked to establish the cause. This README flags the discrepancies rather than silently choosing one total.

## Limitations and future improvements

Potential next steps for strengthening the project:

- Reconcile run and wicket totals across KPI cards, phase charts, and year-wise trends.
- Document the exact DAX definitions and delivery-exclusion rules for each metric.
- Add the exact Kaggle dataset title and source-page URL for reproducible attribution.
- Add a data dictionary describing source fields and calculated columns.
- Standardize file and folder spelling (for example, the existing `screeshots` folder and workbook filenames) in a future repository update, updating all references at the same time.
- Add a methodology section explaining how each dashboard filter affects the measures.

## Dataset attribution

The project owner identified **Kaggle** as the source platform. The exact dataset page, publisher, and dataset license were not included in the supplied project details. Add those details from the original Kaggle dataset page so users can verify provenance and comply with its terms.

[Kaggle datasets](https://www.kaggle.com/datasets)

## License and reuse

No repository-level **LICENSE** file was present in the repository structure reviewed for this README. Therefore, this README does not assign an open-source license to the project. The dataset may also have separate terms set by its Kaggle publisher. Check the original dataset license and permissions before redistributing, reusing, or modifying the data or workbook contents.

## Author

**Altaf Khan**

- GitHub: [@mraltafkhan322-art](https://github.com/mraltafkhan322-art)

---

*This README documents the repository structure and project details supplied by the author, together with information visible in the committed dashboard screenshots. Workbook-specific formulas, relationships, and source-dataset licensing should be verified directly in the Excel files and original Kaggle dataset page.*
