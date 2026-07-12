# ⚡ EV Adoption Analysis — Global Intelligence Dashboard

<div align="center">

![EV Adoption](https://img.shields.io/badge/Domain-Electric%20Vehicles-00d4aa?style=for-the-badge&logo=tesla)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-PostgreSQL%20%2F%20SQLite-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Chart.js](https://img.shields.io/badge/Dashboard-Chart.js-FF6384?style=for-the-badge&logo=chart.js&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**A comprehensive end-to-end Data Analytics & Business Intelligence project analysing global Electric Vehicle adoption trends from 2018 to 2024 across 10 major markets.**

[🚀 Live Dashboard](#-live-dashboard) · [📊 Features](#-features) · [🛠️ Tech Stack](#️-tech-stack) · [📁 Project Structure](#-project-structure) · [🚀 Getting Started](#-getting-started) · [📈 Key Insights](#-key-insights)

---

![Dashboard Preview](https://raw.githubusercontent.com/yourusername/ev-adoption-analysis/main/assets/preview.png)

</div>

---

## 🚀 Live Dashboard

Open `dashboards/index.html` directly in any modern browser — **no server or install needed**.

> All 7 interactive dashboard tabs work fully offline via Chart.js CDN.

---

## 📊 Features

### Interactive Dashboard (7 Tabs)
| Tab | What it shows |
|-----|--------------|
| 🌍 **Overview** | Global KPIs, sales volume, market share by country, trend lines, key insights |
| 📈 **Adoption Trends** | Country deep-dive, YoY growth, region mix, full sortable data table |
| 🔌 **Infrastructure** | Charging station growth, density ratio, infra-vs-adoption scatter, range evolution |
| 🏛️ **Policy Impact** | Subsidy vs adoption correlation, tier analysis, oil price effect |
| 🏭 **Manufacturers** | Market share by brand, price-range bubble chart, segment breakdown |
| 🌱 **Environment** | CO₂ reduction trend, cumulative savings, projection to 2030 |
| 🔮 **Forecast** | Price parity trend, share forecast to 2030, bull/base/bear scenarios |

### Dynamic Filters
- **Country** selector (All / individual)
- **Region** selector (Europe / Asia Pacific / North America)
- **Year range** slider (2018–2024)
- All charts and KPIs update instantly on filter change

### Python Analytics Module (`src/ev_analysis.py`)
- CAGR computation per country
- Pearson correlation: infrastructure density ↔ adoption
- Subsidy tier impact analysis
- CO₂ reduction quantification + linear projection to 2030
- Price trend and technology evolution
- Manufacturer market concentration (Herfindahl-style)
- CLI with `--country` and `--year` filters
- Exports structured JSON results

### SQL Query Library (`src/ev_queries.sql`)
- DDL for PostgreSQL / SQLite
- 20+ analytical queries covering all dimensions
- Window functions (LAG, RANK, running totals)
- Subsidy impact joins
- Ready for Power BI / Tableau direct query

---

## 🛠️ Tech Stack

```
┌─────────────────────────────────────────────────────────────┐
│                      Tech Stack                             │
├──────────────┬──────────────────────────────────────────────┤
│ Layer        │ Tools                                        │
├──────────────┼──────────────────────────────────────────────┤
│ Data         │ CSV (structured), Python pandas              │
│ Analytics    │ Python · pandas · NumPy · SciPy · scikit-learn│
│ Database     │ SQL (PostgreSQL 15+ / SQLite 3.35+)          │
│ Visualisation│ Chart.js 4.4 · HTML5 · CSS3 · Vanilla JS     │
│ Notebook     │ Jupyter (optional deep-dive)                 │
│ Export       │ JSON results · Excel-ready CSV               │
└──────────────┴──────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
ev-adoption-analysis/
│
├── 📊 dashboards/
│   └── index.html              # Main interactive dashboard (open in browser)
│
├── 📦 data/
│   ├── ev_adoption_data.csv    # Country-level adoption data (2018–2024)
│   └── ev_manufacturers.csv   # Model-level sales, range & price data
│
├── 🐍 src/
│   ├── ev_analysis.py          # Core Python analytics module (CLI-ready)
│   └── ev_queries.sql          # Full SQL query library (PostgreSQL/SQLite)
│
├── requirements.txt            # Python dependencies
└── README.md                   # This file
```

---

## 🚀 Getting Started

### 1 · Open the Dashboard (no install)
```bash
# Clone the repo
git clone https://github.com/yourusername/ev-adoption-analysis.git
cd ev-adoption-analysis

# Open dashboard in browser
open dashboards/index.html          # macOS
start dashboards/index.html         # Windows
xdg-open dashboards/index.html      # Linux
```

### 2 · Run Python Analysis
```bash
# Install dependencies
pip install -r requirements.txt

# Full analysis (all countries, all years) → saves data/analysis_results.json
python src/ev_analysis.py

# Single country deep-dive
python src/ev_analysis.py --country Norway

# Snapshot for a specific year
python src/ev_analysis.py --year 2024

# Combined filter
python src/ev_analysis.py --country China --year 2023
```

### 3 · Run SQL Queries

**SQLite (zero setup):**
```bash
sqlite3 ev.db < src/ev_queries.sql
```

**PostgreSQL:**
```sql
-- Connect to your DB, then:
\i src/ev_queries.sql
```

**Load CSV into SQLite:**
```python
import pandas as pd, sqlite3
conn = sqlite3.connect('ev.db')
pd.read_csv('data/ev_adoption_data.csv').to_sql('ev_adoption', conn, if_exists='replace', index=False)
pd.read_csv('data/ev_manufacturers.csv').to_sql('ev_manufacturers', conn, if_exists='replace', index=False)
conn.close()
```

---

## 📈 Key Insights

| Finding | Detail |
|---------|--------|
| 🏆 **Norway leads globally** | 118% EV market share in 2024 (more EVs than total new car registrations due to fleet mix) |
| 🇨🇳 **China dominates volume** | 11M EV sales in 2024 — ~50% of global EV sales |
| 📉 **Prices falling fast** | Global avg EV price dropped from ~$47K (2018) to ~$35K (2024) |
| 🔌 **Infrastructure is key** | Pearson r ≈ 0.82 between charging density and EV market share |
| 💰 **Subsidies matter (but not always)** | Norway has 0 direct subsidy yet leads — long-term policy builds self-sustaining demand |
| 🌱 **CO₂ impact accelerating** | From 5.5M tonnes saved (2018) to 27M+ tonnes (2024) annually across tracked markets |
| 🚀 **India is the next frontier** | EV share jumped from 0.17% (2018) to 3.71% (2024) — fastest % growth trajectory |
| 🔮 **2030 projection** | Base case: global average EV share reaches ~46% by 2030 |

---

## 📊 Dataset Overview

### `ev_adoption_data.csv`
| Column | Description |
|--------|-------------|
| Year | 2018 – 2024 |
| Country | 10 major markets |
| Region | Europe / Asia Pacific / North America |
| EV_Sales | Annual battery + plug-in hybrid EV units sold |
| Total_Auto_Sales | Total new vehicle registrations |
| EV_Share_Pct | EV as % of total auto sales |
| Charging_Stations | Public charging points |
| Avg_Range_km | Fleet average range |
| Avg_Price_USD | Average transaction price |
| Govt_Subsidy_USD | Direct purchase incentive |
| CO2_Reduction_MT | Estimated CO₂ saved vs ICE (million tonnes) |
| GDP_Per_Capita | USD |
| Oil_Price_USD | Annual Brent crude average |

### `ev_manufacturers.csv`
Model-level data: manufacturer, country, model name, sales, segment, range, price, battery capacity, charge time.

---

## 🗺️ Roadmap

- [ ] Add real-time data pipeline (IEA API integration)
- [ ] Expand to 30+ countries
- [ ] Machine learning adoption forecasting model
- [ ] Power BI `.pbix` template
- [ ] Streamlit web app version
- [ ] Battery cost curve analysis ($/kWh)

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

## 👤 Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- Portfolio: [yourportfolio.com](https://yourportfolio.com)

---

<div align="center">

⭐ **Star this repo if you found it useful!** ⭐

*Built with ❤️ using Python · SQL · Chart.js*

</div>
