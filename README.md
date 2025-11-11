# 🌍 COVID-19 Business Impact Dashboard  (Python + Tableau)

🔗 **Live Dashboard:** [View on Tableau Public]([https://public.tableau.com/views/your-dashboard-link](https://public.tableau.com/views/your-dashboard-link))

> A data-driven story of how COVID-19 reshaped business mobility, policy stringency, and economic recovery across major global economies — built with **Python** for data processing and **Tableau** for visualization.

---

## 🧭 Overview

This project explores the **macroeconomic and behavioral impact** of the COVID-19 pandemic using open data sources.  
It measures how **government policies** and **public mobility patterns** influenced **economic recovery trends** from 2020 to 2023.

**Analyzed Countries:**  
🇮🇳 India · 🇬🇧 United Kingdom · 🇺🇸 United States · 🇩🇪 Germany · 🇯🇵 Japan · 🇧🇷 Brazil · 🇦🇺 Australia · 🇿🇦 South Africa

---

## ⚙️ Workflow Summary

| Stage | Tool | Description |
|:------|:-----|:-------------|
| **Data Extraction** | Python | Pulled data from OWID, Google Mobility & World Bank APIs |
| **Data Cleaning & Prep** | Pandas | Merged datasets, computed derived metrics, handled missing values |
| **Feature Engineering** | Python | Built Mobility Index, 3-month rolling metrics, per-capita cases |
| **Visualization** | Tableau | Designed a multi-sheet interactive dashboard with KPIs and time-series visuals |

---

## 📊 Key Insights

📈 **Mobility vs Stringency:** Countries with stricter lockdowns (high stringency) saw slower mobility recovery.  
💹 **Economic Recovery:** India and Brazil rebounded faster post-2021, while Japan and Germany showed slower GDP normalization.  
📉 **Mobility Lag Effect:** GDP recovery typically followed mobility recovery with a lag of 3–5 months.  
⚖️ **Policy Balance:** Moderate policy stringency correlated with steadier long-term recovery.  

---

## 🧩 Dashboard Features

| Section | Description |
|----------|--------------|
| **Executive KPIs** | Overview of total cases, deaths, avg stringency & mobility |
| **Mobility vs Stringency** | Dual-axis trend comparing lockdown intensity and movement |
| **Country Comparison** | Heatmap visualizing mobility recovery across nations |
| **Recovery Timeline** | GDP index proxy tracking economic rebound (baseline = 100) |

🎨 **Color Logic:**  
- Red → Negative mobility (lockdown)  
- White → Near normal  
- Green → Recovery above baseline  

---

## 🧠 Data Model & Metrics

| Metric | Description |
|---------|--------------|
| `Mobility_Index` | Average of retail, workplace & transit mobility % change |
| `Cases_per_100k` | Population-normalized new case rate |
| `Cases_3M_Rolling` | 3-month rolling average of new cases |
| `Mobility_3M_Rolling` | 3-month rolling average of mobility |
| `gdp_index_proxy` | GDP recovery proxy (baseline 100 = pre-COVID) |
| `Stringency_Bucket` | Low / Medium / High lockdown classification |

---

## 🛠 Tech Stack

- **Python** → Data Extraction & Cleaning (`pandas`, `numpy`, `matplotlib`)
- **APIs** → Our World in Data · Google Mobility · World Bank
- **Tableau** → Interactive Dashboard Design
- **GitHub** → Version Control & Portfolio Hosting

---

## 📁 Repository Structure

Covid19_Business_Impact_v2/
├── data/
│ ├── raw/ # raw + synthetic sample data
│ └── processed/ # cleaned CSV ready for Tableau
├── images/ # charts & screenshots
├── notebooks/ # Jupyter notebook for ETL + API fetch
├── tableau/ # dashboard build guide
└── README.md # documentation (this file)



