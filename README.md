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

---

## 1.2 Initial Data Exploration

**Steps performed:**  
- Displayed first few rows of each dataset  
- Checked missing values per column  
- Identified top 10 countries by total confirmed cases  
- Plotted bar chart for top 10 countries  
- Plotted line chart of daily new cases worldwide  

> Image: Bar chart of top 10 countries by confirmed cases
>  <img width="989" height="590" alt="1 2" src="https://github.com/user-attachments/assets/97c927f4-10c1-4211-bccb-f62d2806c1e2" />

> Image: Line chart of daily new cases worldwide
> <img width="1277" height="557" alt="1 2 2" src="https://github.com/user-attachments/assets/d0c6c972-d330-4ea0-86e1-1a0eab0dc83e" />


---

## 2. Iran Analysis

### 2.1 Filter Data
- Extracted Iran data from `full_grouped.csv`  
- Sorted by date to ensure chronological order  

### 2.2 Compute Daily New Cases
- Computed daily new cases by differencing cumulative `Confirmed` column  
- Stored in a new column `NewCases`  
- Plotted daily new cases to visually inspect waves  

> Image: Line chart of daily new COVID-19 cases in Iran
<img width="1016" height="545" alt="2 2" src="https://github.com/user-attachments/assets/515a02a9-88ff-4be3-9ed3-22adf3308d59" />
<img width="1387" height="590" alt="2 2 2" src="https://github.com/user-attachments/assets/7a3a10dd-d05b-433b-8af0-f1e94fc76564" />


### 2.3 Wave Detection & Plotting

**Steps performed:**  
- Converted cumulative counts to numeric and removed anomalies  
- Aggregated data by date to ensure a single value per day  
- Computed daily new cases and clipped negative values  
- Applied 7-day rolling average for smoothing  
- Detected peaks using `find_peaks`  
- Plotted daily cases, smoothed series, detected peaks, and shaded wave regions  

> Image: Smoothed daily cases with peaks and wave regions
<img width="1387" height="590" alt="2 3" src="https://github.com/user-attachments/assets/80f0440b-be69-49bb-9537-033bb0b1e675" />

### 2.4 Compute Wave Deaths & CFR
- Built daily deaths series from cumulative `Deaths`  
- Summed deaths per wave  
- Calculated per-wave CFR (`deaths / cases * 100`)  
- Plotted side-by-side bar charts of total cases and deaths with CFR annotations  

> Image: Bar chart of total cases vs deaths per wave with CFR
<img width="989" height="589" alt="2 4" src="https://github.com/user-attachments/assets/7ce548df-7e73-49b7-9679-84fc932264ab" />

### 2.5 Death Peak Detection & Case→Death Lag
- Smoothed daily deaths using same 7-day window  
- Detected death peaks  
- Computed lag in days between each case wave peak and subsequent death peak  
- Plotted smoothed cases and deaths together with annotated peaks  

> Image: Line chart of smoothed cases (blue) and deaths (red) with peak annotations

---<img width="1389" height="590" alt="2 5" src="https://github.com/user-attachments/assets/93ad15cc-8820-47ff-b2b1-0cefdc65d523" />


## Outputs
- `iran_waves_summary.csv` : Detected wave summary for Iran  
- `iran_waves_enriched.csv` : Waves enriched with deaths and CFR  
- Analytical charts for trend visualization and comparison

---

## Conclusion
- Conducted descriptive analysis for continents and Iran.  
- Detected Iran’s waves accurately, computed deaths and CFR for each wave.  
- Outputs are ready for dashboards or presentation use.
