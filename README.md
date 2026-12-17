# GreenFlow Alberta — Methane Review Prioritization

**An early-warning Power BI dashboard that ranks Alberta oil & bitumen operators for methane review, built on public AER ST60 data with Azure Data Factory, Azure SQL and Power BI.**

![GreenFlow Alberta dashboard demo](images/GreenFlow_Alberta_dashboard_demo.gif)

> Academic capstone project — SAIT Business Intelligence Data Analysis & Reporting, 2026.
> Uses public AER ST60 data. **Not affiliated with or endorsed by the Alberta Energy Regulator (AER).**

---

## The problem

Alberta's oil batteries report how much gas they vent and flare every month, but with 300+ operators and hundreds of thousands of battery-month records, it is hard to see **who to look at first**. GreenFlow turns that monthly reporting into a short, explainable review list:

- **Which operators have high methane intensity** compared with their peers?
- **Whose intensity is getting worse** right now?
- **Where is the volume** large enough to matter?
- **How has the province performed** since 2020, and can the results be trusted?

## Key results

| Metric | Value |
|---|---|
| Battery-month rows loaded | **689K** (Jan 2020 → Sep 2026) |
| Operators reporting (Apr–Sep 2026) | **364** |
| Eligible operators scored | **315** (86.5%) |
| Operators flagged for review (Priority + Review tiers) | **88** |
| Methane-weighted volume (MAV, m³), 2020 → 2025 | **140.9M → 93.0M m³** (−34.0%) |
| Methane intensity (MAGDI, m³ MAV per 1,000 BOE), 2020 → 2025 | **174 → 98** |
| Venting share of gas disposal, 2020 → 2025 | **24% → 10%** |
| Flaring share of gas disposal, 2020 → 2025 | **76% → 90%** |

## Dashboard pages

### 1. Early Warning
Six-month window (Apr–Sep 2026). KPI strip, an **Operator Review Matrix** (intensity vs. 3-month trend, bubble size = volume, colour = tier) split into four quadrants, and a **battery location map** coloured by tier. Filters: trend threshold, flare efficiency, tier, AER field centre.

![Early Warning page](images/early-warning-demo.gif)

### 2. Historical Performance
Complete years 2020–2025. Annual methane-weighted volume split by venting vs. flaring, MAGDI trend, a **decomposition tree** (field centre → operator → battery), and a **recent vs. historical** classification (new concern, persistent concern, routine monitoring, historical context).

![Historical page](images/historical-demo.gif)

### 3. Data Quality & Methodology
Reporting coverage by year, excluded operators and why, **sensitivity tests** for flare efficiency (98% vs. 91%) and the rising-trend threshold (5%–20%), and the full methodology and limits.

![Data Quality page](images/data-quality-demo.gif)

## Methodology

**Methane-weighted volume (MAV)**
```
MAV = 0.90 × vented m³ + 0.018 × flared m³
```
Assumes 90% methane in vented gas and 98% flare efficiency (2% unburned × 0.90).

**Methane intensity (MAGDI)**
```
MAGDI = MAV ÷ production BOE × 1,000
BOE   = oil m³ × 6.29 + gas 10³m³ × 5.89
```

**Flags** (each worth 1 point)
1. Six-month MAGDI above the median of eligible operators
2. MAGDI in the last 3 months more than 10% above the previous 3 months
3. Top 25% of operators by MAV

**Score → tier:** 0 = Low signal · 1 = Watch · 2 = Review · 3 = Priority.
Benchmarks are province-wide. An operator is eligible when it reported production in all 6 months of the window.

**Validation checks:** totals reconcile to AER ST60 · no duplicate battery-months · no orphan keys · no negative volumes · operators matched by operator code (46 renamed operators handled).

See [`docs/methodology.md`](docs/methodology.md) for the full write-up, including sensitivity results.

## Architecture

```
AER ST60 monthly files
        ↓
Azure Data Factory (monthly trigger: PL_Load_Monthly → PL_Load_Staging)
        ↓
Azure SQL Database — star schema
        ↓
Power BI (DAX measures for MAV, MAGDI, flags, score and tiers)
```

### Data model (star schema)

| Table | Type | Key columns |
|---|---|---|
| `Fact_Records` | Fact — one row per battery per month | `Record_ID` (PK), `Battery_ID`, `Date_ID`, `Operator_ID` (FKs), gas vented, gas flared, oil production, gas production |
| `Dim_Facility` | Dimension | `Battery_ID`, field centre, facility type |
| `Dim_Operator` | Dimension | `Operator_ID`, operator name |
| `Dim_Date` | Dimension — one row per month | `Date_ID`, date, month, year, month index |

## Repository structure

```
greenflow-alberta/
├── README.md
├── images/          # dashboard screenshots
├── docs/            # methodology and limits
├── sql/             # Azure SQL table definitions and transformation scripts
├── pipeline/        # Azure Data Factory pipeline exports (JSON)
├── powerbi/         # .pbix report and DAX measures
└── data/            # how to get the AER ST60 source data (raw data not included)
```

## Limits

- MAGDI is an index of **reported venting and flaring**, not measured emissions. Leaks, pneumatics, tanks and compressors are not covered.
- The 0.90 methane fraction and 98% flare efficiency are assumptions (91% is tested on the Data Quality page).
- Thresholds are analytical choices, not AER rules. Tiers are **review priorities, not compliance findings**.
- Battery locations are approximate (± 2 km).

## Tools

Azure Data Factory · Azure SQL Database · T-SQL · Power BI · DAX · Power Query

## Team

SAIT BI capstone, Fall 2026.

| Name | Role |
|---|---|
| **Khalid Ndari** | Project Lead |
| Eleni Liyew | Data Modeling & Architecture Lead |
| Bhavjeet Brar | Data Modeling & Architecture |
| Mohamed Taarabet | Visualization Lead |
| Nathan Samuda | Visualization |

Instructor: Erin Gates

## Data source & disclaimer

Data: Alberta Energy Regulator, **ST60 — Upstream Petroleum Industry Flaring, Incineration and Venting** (public monthly reports). This is an independent academic project. It is not affiliated with or endorsed by the AER, and its results are not regulatory or compliance findings.

## Contact

Khalid Ndari — [LinkedIn](https://www.linkedin.com/in/khalid-ndari-33670121b) · ndarikhalid1@gmail.com
