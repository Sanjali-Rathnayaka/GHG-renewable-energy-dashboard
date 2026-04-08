# 🌍 GHG & Renewable Energy Dashboard (2000–2021)

A data-driven analysis of global Greenhouse Gas (GHG) emissions and renewable energy adoption, built using **SQL Server** for data engineering and **Power BI** for interactive visualization.

> **Course:** Advanced SQL and Cloud Databases (LB2224)  
> **Institution:** General Sir John Kotelawala Defence University — Intake 41  
> **Program:** BSc in Applied Data Science Communication  

---

## 👥 Team Members

| Register No     | Name                        |
|-----------------|-----------------------------|
| D/ADC/24/0005   | M.I.P. Dissanayaka          |
| D/ADC/24/0010   | R.B.P.B.M.R.P. Halkewela    |
| D/ADC/24/0042   | R.M.U. Sanjali              |
| D/ADC/24/0043   | K.K.S.R. Senadeera          |

---

## 📌 Project Overview

This project examines the temporal relationship between global renewable energy adoption and greenhouse gas emissions across countries from 2000 to 2021. It uses two datasets from the **UN SDG Global Database**:

- **SDG 7.2.1** — Renewable energy share in total final energy consumption (%)
- **SDG 13** — Total GHG emissions (CO₂-equivalent, MT)

The pipeline covers end-to-end data engineering in SQL Server, followed by a 3-page interactive Power BI dashboard with advanced DAX measures.

---

## 🗂️ Repository Structure

```
ghg-renewable-energy-dashboard/
│
├── sql/
│   ├── 01_rename_tables.sql
│   ├── 02_remove_columns.sql
│   ├── 03_standardize_column_names.sql
│   ├── 04_check_data_types.sql
│   ├── 05_apply_data_types.sql
│   ├── 06_find_null_values.sql
│   ├── 07_check_duplicates.sql
│   ├── 08_create_views.sql
│   └── 09_combined_view.sql
│
├── powerbi/
│   └── GHG_Renewable_Dashboard.pbix
│
├── data/
│   ├── EG_FEC_RNEW.csv          # Renewable Energy dataset (raw)
│   └── EN_ATM_GHGT_AIP.csv      # GHG Emissions dataset (raw)
│
├── report/
│   └── TASK_03_FINAL_REPORT.pdf
│
└── README.md
```

---

## 🛠️ Tech Stack

| Tool            | Purpose                                      |
|-----------------|----------------------------------------------|
| SQL Server (SSMS) | Data import, cleaning, transformation, views |
| Power BI Desktop | Dashboard design, DAX measures, visuals      |
| Power Query      | Data transformation before modelling         |
| UN SDG Database  | Source of raw datasets                       |

---

## 🔄 Methodology

### 1. Data Import
- Downloaded CSV datasets from the [UN SDG Data Portal](https://unstats.un.org/sdgs/dataportal)
- Imported into SQL Server database `UN_RenewClimate_DB` using the Import Flat File wizard

### 2. SQL Cleaning Pipeline

| Step | Action |
|------|--------|
| 1 | Rename tables to `GHG_Emissions` and `Renewable_Energy` |
| 2 | Drop redundant metadata columns (Goal, Target, Source, FootNote, etc.) |
| 3 | Standardize column names across both tables |
| 4 | Inspect and validate data types |
| 5 | Apply correct data types (INT for Year, FLOAT for Value, VARCHAR for text) |
| 6 | Detect and handle NULL values |
| 7 | Check for and confirm absence of duplicate rows |

### 3. SQL Views Created

| View | Description |
|------|-------------|
| `vw_Renewable_Energy` | Cleaned renewable energy data with typed columns |
| `vw_GHG_Emissions` | Cleaned emissions data with typed columns |
| `vw_RE_GHG_Combined` | INNER JOIN of both views on Country and Year |

### 4. Power BI Data Model

Three dimensional tables were created in DAX:
- `Dim_Country` — Unified country dimension
- `Dim_Indicator` — Unified series/indicator dimension
- `Dim_Year` — Year dimension for time intelligence

Relationships are Many-to-One from both fact tables to each dimension.

---

## 📊 Dashboard Pages

### Page 1 — Global GHG Emissions Overview
- KPI Cards: Avg Emission, Emissions Since 2015, YoY Change
- Clustered Bar Chart: Country ranking by average GHG indicator
- Column Chart: Emissions trend since 2015
- Decomposition Tree: Total emissions by year and country
- Map: Geographic distribution of YoY % change
- Area Chart: Year-over-year emissions change (%)

### Page 2 — Renewable Energy Progress Dashboard
- KPI Cards: Avg Renewable, Renewable Since 2015, YoY Change
- Bar Chart: Country ranking by renewable energy indicator
- Gauge: Progress toward renewable energy target (%)
- Column Chart: Renewable energy trend since 2015
- Decomposition Tree: Total renewable by year and country
- Map: Geographic distribution of renewable YoY growth
- Line Chart: Renewable energy YoY change (%)

### Page 3 — Comparative Analysis & Deep Dive Explorer
- KPI Cards: Total Emission, Total Renewable, Avg Emission, Avg Renewable
- Table: Country-level side-by-side comparison
- Waterfall Chart: Yearly change in avg emissions and renewables by country
- Line Chart: GHG vs Renewable indicator trend (dual axis)
- Scatter Plot: Avg Emission vs Avg Renewable by country
- Map: Global distribution of both indicators

---

## 📐 Key DAX Measures

```dax
Avg Emission = AVERAGE(GHG_Emissions[Value])

Avg Renewable = AVERAGE(Renewable_Energy[Value])

Emission Since 2015 =
[Avg GHG Indicator] - CALCULATE([Avg GHG Indicator], DimYear[Year] = 2015)

Emissions YoY % =
VAR PrevYear = CALCULATE([Total Emission],
    GHG_Emissions[Year] = SELECTEDVALUE(GHG_Emissions[Year]) - 1)
RETURN DIVIDE([Total Emission] - PrevYear, PrevYear)

Emission Rank =
RANKX(ALL(GHG_Emissions[Country]), [Avg Emission], , DESC)

Progress vs Target (%) =
DIVIDE([Avg Renewable Indicator], [Renewable Target])
```

---

## 📈 Key Findings

- Global average GHG emissions stand at **498.42 MT CO₂-eq** per country — far above sustainable levels
- Global average renewable energy share is only **27.51%** — less than one-third of total energy
- The **USA, EU, and Russia** account for a disproportionate share of total global emissions
- Emissions dropped sharply around **2020**, correlated with COVID-19 economic slowdown — not structural policy change
- **African and South Asian nations** lead in renewable energy share (driven by hydropower and biomass), yet contribute least to total GHG emissions
- No strong inverse correlation exists between renewable adoption and emission reductions at the country level — structural factors (industrial intensity, consumption) dominate

---

## ⚠️ Limitations

- Country-level aggregate data — sub-national and sectoral variation is not captured
- No per-capita normalization of GHG emissions across countries
- Renewable energy data is not broken down by technology type
- Data coverage varies by country, creating gaps in comparability
- Correlations identified are not causal relationships

---

## 🔮 Future Work

- Integrate machine learning for predictive emissions forecasting
- Add per-capita normalization for cross-country comparability
- Expand to include energy efficiency and GDP indicators
- Automate pipeline with scheduled SQL jobs and Power BI refresh

---

## 📄 Data Sources

| Dataset | SDG | Source |
|---------|-----|--------|
| Renewable energy share in total final energy consumption | SDG 7.2.1 | [UN SDG Global Database](https://unstats.un.org/sdgs/dataportal) |
| Total GHG emissions (CO₂-equivalent) | SDG 13.2.2 | [UN SDG Global Database](https://unstats.un.org/sdgs/dataportal) |

---

## 📃 License

This project was submitted as an academic assignment. All datasets belong to the United Nations SDG Global Database. Code and dashboard are provided for educational reference.
