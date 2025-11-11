# Tableau Build Guide — v2

1) Connect to `data/processed/covid_business_impact_processed.csv`.
2) Key fields: `date` (Date), `Year` (Number), `Month` (String), `country`, `iso_code`.
3) Calculations:
   - Recovery Index = ZN([Mobility_Index]) + (100 - ZN([stringency_index]))/5
4) Worksheets:
   - KPIs, Mobility vs Stringency (dual-axis), Country Heatmap, Recovery Timeline.
5) Publish to Tableau Public and link it in README.
