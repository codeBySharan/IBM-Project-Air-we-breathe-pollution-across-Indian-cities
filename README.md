[README.md](https://github.com/user-attachments/files/36533249/README.md)
# 🇮🇳 Air We Breathe: Pollution Across Indian Cities

An exploratory data analysis of daily air quality measurements across **26 Indian cities** from **2015 to 2020**, sourced from India's Central Pollution Control Board (CPCB).

> **Student:** Sharan Shetty &nbsp;|&nbsp; **Roll No:** 26250194 &nbsp;|&nbsp; **Branch:** MCA — Year 1 &nbsp;|&nbsp; **College:** St. Aloysius &nbsp;|&nbsp; **Date:** 19/12/2026

---

## 📊 Live Report

Open `archive/report.html` directly in any modern browser — no server or install needed.

The report is a fully self-contained interactive dashboard with:
- Sticky left navigation panel
- Student & project info panel (right)
- 14 Key Performance Indicator cards
- 10 analysis sections with charts, tables, and heatmaps
- **AI Assist** chat powered by Groq (bring your own free API key)

---

## 📁 Project Structure

```
MyProject/
└── archive/
    ├── report.html        # Main interactive dashboard (open this)
    ├── analysis.py        # Python EDA script — produces results.json
    ├── results.json       # Pre-computed analysis output (consumed by report.html)
    ├── city_day.csv       # Primary dataset — daily AQI & pollutant readings per city
    ├── city_hour.csv      # Hourly readings per city
    ├── stations.csv       # Monitoring station metadata
    ├── station_day.csv    # Daily readings at the station level
    └── station_hour.csv   # Hourly readings at the station level
```

---

## 🗃️ Dataset

| Attribute | Value |
|---|---|
| **Source** | [Kaggle — Air Quality Data in India (CPCB)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) |
| **Primary file** | `city_day.csv` |
| **Total rows** | 29,531 daily records |
| **Cities** | 26 (across 15+ Indian states) |
| **Years** | 2015 – 2020 |
| **Pollutants** | PM2.5, PM10, NO, NO2, NOx, NH3, CO, SO2, O3, Benzene, Toluene, Xylene |
| **Target variable** | AQI (Air Quality Index) + AQI_Bucket category |

---

## 🧹 Data Cleaning

Five cleaning steps were applied in `analysis.py`:

| Step | Issue | Action |
|---|---|---|
| 1 | Unparseable / missing dates | Rows dropped |
| 2 | Duplicate (City, Date) pairs | Kept first, dropped rest |
| 3 | PM10 = 1000.0 (sensor sentinel) | Capped to 999.0 |
| 4 | PM2.5 ≥ 900 µg/m³ (overflow artefacts) | Set to null |
| 5 | AQI > 500 (above CPCB scale) | AQI & bucket set to null |

---

## 📈 Report Sections

| # | Section | What it covers |
|---|---|---|
| ★ | **KPIs** | 14 key performance indicators — coverage, trends, WHO comparisons |
| 0 | **About the Data** | Dataset description, column types, data preview table |
| 1 | **Data Cleaning** | Cleaning steps applied, before/after counts, missing value heatmap |
| 2 | **Data Distribution** | Per-pollutant histograms, box plots, skewness stats |
| 3 | **Data Correlation** | Heatmap + ranked correlation pairs + interactive scatter plot |
| 4 | **AQI Trends Over Time** | National yearly trend + monthly seasonality |
| 5 | **City Air Quality Rankings** | All 26 cities ranked by average AQI |
| 6 | **AQI Category Distribution** | Days per bucket (Good → Severe) |
| 7 | **Pollutant Statistics** | Mean, median, std, min, max, IQR for all 12 pollutants |
| 8 | **Data Quality — Missing Values** | Per-column coverage and missing % |
| 9 | **Full City AQI Table** | Complete city rankings with category badges |

---

## 🔑 Key Findings

- **Most polluted city:** Ahmedabad (avg AQI 452 — Severe)
- **Cleanest city:** Aizawl (avg AQI 35 — Satisfactory)
- **National AQI improved ~46%** from 2015 (212) to 2020 (113), partly due to COVID-19 lockdowns
- **Peak pollution month:** November (avg AQI 241 — winter smog season)
- **Cleanest month:** July (avg AQI 111 — monsoon washout effect)
- **PM2.5 avg (67.5 µg/m³)** is **4.5× above** the WHO annual guideline of 15 µg/m³
- **~26%** of all days were rated Poor, Very Poor, or Severe

---

## 🤖 AI Assist Feature

The report includes an embedded AI chat powered by **Groq** (`llama-3.3-70b-versatile`).

**How to use:**
1. Get a free API key at [console.groq.com/keys](https://console.groq.com/keys)
2. Click the **AI Assist** button (bottom-right corner of the report)
3. Paste your key and press **Save**
4. Ask any question about the data, analysis, or findings

The AI is pre-loaded with the full dataset context — city rankings, yearly trends, pollutant statistics, WHO limits, and cleaning decisions. Your API key is never stored beyond the browser session.

**Example questions:**
- *"Which city improved the most from 2015 to 2020?"*
- *"How does Delhi's PM2.5 compare to the WHO guideline?"*
- *"Why is pollution higher in winter months?"*
- *"What percentage of days had hazardous air quality?"*

---

## ⚙️ Running the Analysis Script

> The `results.json` file is already pre-computed and committed. You only need to re-run the script if you modify the source CSVs.

**Requirements:** Python 3.8+, no external dependencies (uses only stdlib).

```bash
cd archive
python analysis.py
```

This regenerates `results.json`. Refresh `report.html` to see updated results.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Data analysis | Python 3 (stdlib: `csv`, `json`, `math`, `datetime`, `collections`) |
| Visualisation | [Chart.js 4.4](https://www.chartjs.org/) (CDN, no install) |
| Dashboard | Pure HTML + CSS + vanilla JavaScript |
| AI chat | [Groq API](https://groq.com/) — `llama-3.3-70b-versatile` |

---

## 📄 License

This project is for academic purposes. The dataset is sourced from Kaggle under its original license — see the [dataset page](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) for details.
