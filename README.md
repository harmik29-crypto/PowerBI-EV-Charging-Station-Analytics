# Power BI Dashboard – EV Charging Station Analytics

Multi-page Power BI solution (**Smart EV Charging Intelligence & Operational Analytics**) tracking charging demand, revenue, congestion, energy utilization, and sustainability metrics.

## Data Model (Star Schema)
- **Fact Table:** `FACT_Charging_Sessions`
- **Dimension Tables:** `DIM_Date`, `DIM_Station`, `DIM_User_Vehicle`, `DIM_Energy_Source`

## Key DAX Measures & Visuals
- **Measures:** `Total Sessions`, `Total Revenue`, `Total Energy Delivered`, `Estimated Profit`, `Average Waiting Time`, `Average Customer Rating`, `Total Downtime`, `Peak Hour Sessions`, `Non-Peak Hour Sessions`, `Revenue per kWh`, and `Profit Margin Percentage`.
- **Dashboard Pages:** `VISUAL 1` & `VISUAL 2` featuring KPI cards, area trends, heatmaps, maps, treemaps, waterfall, ribbon, funnel, donut, and decomposition tree visuals.

## Files
- `KRISH.pbix` — Power BI Desktop report
- `EV_Revenue_Optimization_PowerBI_Dataset.xlsx` — Source dataset
- `docs/Smart EV Charging Intelligence.pdf` — Full 27-page technical and analytical report
