# COVID-19 Business Impact Dashboard — v2 (Python + Tableau)
🔗 **Live Dashboard:** [View on Tableau Public]([https://public.tableau.com/views/your-dashboard-link)
](https://public.tableau.com/views/COVID-19BusinessImpactDashboardPythonTableau/Covid19BusinessImpact?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

**Upgrades**
- 8 countries: India, UK, USA, Germany, Japan, Brazil, Australia, South Africa
- Notebook fetches **real World Bank** GDP (current USD) and Unemployment %, plus OWID & Google Mobility
- Extra Tableau fields: Year, Month, Mobility_Index, 3M rolling stats, buckets, per-capita cases

## Structure
```
Covid19_Business_Impact_v2/
├── data/
│   ├── raw/
│   │   └── sample_covid_business_impact_v2.csv
│   └── processed/
│       └── covid_business_impact_processed.csv
├── images/
│   ├── trend_new_cases.png
│   ├── trend_stringency.png
│   ├── trend_mobility_index.png
│   └── trend_gdp_index.png
├── notebooks/
│   └── covid_business_impact_v2.ipynb
├── tableau/
│   └── BUILD_GUIDE.md
└── README.md
```

> Works offline via the synthetic sample. Run the notebook with internet access to rebuild using **live OWID, Google Mobility, and World Bank** data.

_Last generated: 2025-11-11 13:06:10_
