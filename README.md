# Weekly-Executive-Report-automation
This project is an R-based analytics pipeline built to support a **Weekly Executive Report  by:
- Loading datasets from **CSV files** (local) *or* pulling them directly from **Google BigQuery**
- Reshaping wide operational datasets into analysis-ready long format
- Producing **trend charts (time series + regression trend line)** for each **Market × Metric** combination
- Producing **distribution charts (boxplots)** to compare performance across markets
- Processing **weekly state-level metrics** using date ranges embedded in column headers
- Processing **contract labor** data (hours, spend, hourly rate), reshaping/transposing, and plotting trends by business unit

Outputs are saved automatically as **PNG files** for easy insertion into leadership decks and weekly reporting packs.

---

##  Key Features

### 1) Data ingestion (CSV or BigQuery)
You can load data using either:
- Local CSV files (`read.csv(...)`)
- Google BigQuery (`bigrquery + DBI`)

### 2) Market metrics (Monthly trends + distributions)
From `market_data.csv` (or BigQuery equivalent), the script:
- Standardizes column names
- Converts wide date columns → long format using `pivot_longer()`
- Converts dates and filters for months >= July (month ≥ 7)
- Aggregates values (mean) by:
  - `Markets`, `Metric_Name`, `Date`

**Outputs**
- Trend plots saved as:  
  `"<Market>-<Metric>.png"`
- Distribution plots saved as:  
  `"<Metric>-boxplot.png"`

---

### 3) Metric-level aggregation (overall performance view)
The script also aggregates across markets to show metric performance overall:
- Groups by `Metric_Name` and `Date`
- Produces trend plots for each metric
- Creates an overall boxplot image

**Outputs**
- `" <Metric>.png"`
- `"Metrics2.png"`

---

### 4) State-level weekly metrics (date ranges in column headers)
From `state_data.csv` (or BigQuery equivalent), the script:
- Standardizes column names
- Converts wide weekly range columns into long format
- Extracts **start_date** and **end_date** from strings like:
  - `"07/01 - 07/07"`
- Fills missing market names using `zoo::na.locf()`
- Converts numeric strings with commas to numeric values
- Aggregates weekly mean values

**Outputs**
- Trend plots by Market × Metric saved as:  
  `"<Market>-<Metric>.png"`
- Distribution plots saved as:  
  `"<Metric>-boxplot.png"`
- Metric trend plots saved as:  
  `"<Metric>.png"`
- Overall metric distribution saved as:  
  `"Metrics.png"`

---

### 5) Contract labor analytics (spend + hourly rate by business unit)
From `Contract Labor.csv` (or BigQuery equivalent), the script:
- Transposes the dataset to put dates as rows
- Cleans numeric fields (commas, `$`)
- Creates dual-axis charts:
  - Bars: Estimated Spend
  - Line: Avg Hourly Rate (scaled)
- Loops through `business_unit` and saves one plot per unit

**Outputs**
- Saved as:  
  `"plot_<business_unit>.png"`

---

## Packages Used
The script uses:

- **bigrquery** (BigQuery connector)
- **DBI** (database interface)
- **tidyverse** (dplyr, tidyr, readr, stringr)
- **zoo** (carry-forward imputation with `na.locf`)
- **ggplot2** (visualization)
- **scales** (axis formatting)

Install packages:
```r
install.packages(c("bigrquery", "DBI", "tidyverse", "zoo", "ggplot2", "scales"))

