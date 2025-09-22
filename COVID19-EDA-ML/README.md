# 🦠 COVID-19 Exploratory Data Analysis (EDA)

## 📌 Overview
This project performs **Exploratory Data Analysis (EDA)** on global COVID-19 datasets.  
We analyze confirmed cases, deaths, recoveries, weekly changes, and explore key relationships such as recovery and death rates.  

---

## 📂 Dataset
- **Source:** `country_wise_latest.csv` + `worldometer_data.csv`
- **Main Features:**
  - `Confirmed`, `Deaths`, `Recovered`, `Active`
  - `1 week change`, `1 week % increase`
  - `Deaths / 100 Cases`, `Recovered / 100 Cases`, `Deaths / 100 Recovered`
  - `Population`, `WHO Region`

---

## 📊 EDA Highlights
- Top 10 countries by confirmed cases, deaths, recovery rate.
- Weekly changes in confirmed cases per WHO Region.
- Relationships between columns:
  - Population vs Confirmed Cases.
  - Deaths / 100 Cases vs Recovered / 100 Cases.
  - Outlier detection using Boxplots.
- Visualizations using Matplotlib & Seaborn:
  - Barplots
  - Scatterplots
  - Boxplots
  - Heatmaps

---

## 📈 Key Findings
- Larger populations generally correlate with higher confirmed cases (log-log scale).
- Higher recovery rates are often associated with lower death rates.
- Weekly spread varies significantly across WHO Regions.
- Some countries show extreme outliers in cases and deaths.

---

## 🚀 How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/yourusername/covid19-eda.git
