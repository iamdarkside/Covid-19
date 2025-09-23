# COVID-19 Analysis — Iran & Continent Comparison

## Introduction
This project provides a step-by-step analysis of COVID-19 data.  
**Goal:** Compare pandemic burden across continents and analyze Iran as a case study.

**Why it matters:**  
- Continent-level comparison gives a high-level view of burden and peaks.  
- Analyses are descriptive; no causal claims are made.  
- Outputs include clean CSVs, charts, and textual summaries for dashboards or presentations.

---

## 0. Environment Setup

**Steps performed:**  
- Imported all necessary libraries (pandas, numpy, matplotlib, seaborn, Plotly, pycountry, etc.)  
- Configured display options (max columns, plot style, default figure size)  
- Defined data folder path (`data/`)

> Image: Screenshot of library imports and setup

---

## 1. Loading Datasets

**Steps performed:**  
- Read multiple CSV files safely (with error messages if a file is missing)  
- Loaded datasets:  
  - `country_wise_latest.csv` — latest country snapshot  
  - `covid_19_clean_complete.csv` — cumulative country-day time series  
  - `day_wise.csv` — daily world summary  
  - `full_grouped.csv` — aggregated tables  
  - `usa_county_wise.csv` — USA county-level data  
  - `worldometer_data.csv` — supplementary snapshot  

**Initial sanity checks:**  
- Checked dataset shapes  
- Checked column names and date ranges  
- Checked for missing values  

> Image: Preview of first rows of datasets

---

## 1.2 Initial Data Exploration

**Steps performed:**  
- Displayed first few rows of each dataset  
- Checked missing values per column  
- Identified top 10 countries by total confirmed cases  
- Plotted bar chart for top 10 countries  
- Plotted line chart of daily new cases worldwide  

> Image: Bar chart of top 10 countries by confirmed cases  
> Image: Line chart of daily new cases worldwide

---

## 2. Iran Analysis

### 2.1 Filter Data
- Extracted Iran data from `full_grouped.csv`  
- Sorted by date to ensure chronological order  

> Image: Preview of Iran data (first and last rows)

### 2.2 Compute Daily New Cases
- Computed daily new cases by differencing cumulative `Confirmed` column  
- Stored in a new column `NewCases`  
- Plotted daily new cases to visually inspect waves  

> Image: Line chart of daily new COVID-19 cases in Iran

### 2.3 Wave Detection & Plotting

**Steps performed:**  
- Converted cumulative counts to numeric and removed anomalies  
- Aggregated data by date to ensure a single value per day  
- Computed daily new cases and clipped negative values  
- Applied 7-day rolling average for smoothing  
- Detected peaks using `find_peaks`  
- Plotted daily cases, smoothed series, detected peaks, and shaded wave regions  

> Image: Smoothed daily cases with peaks and wave regions

### 2.4 Compute Wave Deaths & CFR
- Built daily deaths series from cumulative `Deaths`  
- Summed deaths per wave  
- Calculated per-wave CFR (`deaths / cases * 100`)  
- Plotted side-by-side bar charts of total cases and deaths with CFR annotations  

> Image: Bar chart of total cases vs deaths per wave with CFR

### 2.5 Death Peak Detection & Case→Death Lag
- Smoothed daily deaths using same 7-day window  
- Detected death peaks  
- Computed lag in days between each case wave peak and subsequent death peak  
- Plotted smoothed cases and deaths together with annotated peaks  

> Image: Line chart of smoothed cases (blue) and deaths (red) with peak annotations

---

## Outputs
- `iran_waves_summary.csv` : Detected wave summary for Iran  
- `iran_waves_enriched.csv` : Waves enriched with deaths and CFR  
- Analytical charts for trend visualization and comparison

---

## Conclusion
- Conducted descriptive analysis for continents and Iran.  
- Detected Iran’s waves accurately, computed deaths and CFR for each wave.  
- Outputs are ready for dashboards or presentation use.
