[← Back to OM 621](om-621.md)

# OM 621 — Assignments 2 & 3: Transportation Cost & Delivery Delay Analytics

## Assignment 2: Exploratory Data Analysis & Visualizations (Python)
Built on `tr_data_22_24.csv` (multi-year transportation records) in `assignment_2.ipynb`, this notebook examines how delivery delays, shipment timing, and invoice amounts behave across operations.

- **Average delivery delay by mode:** Compares transit lag across shipping modes to highlight slower channels.
- **Delay vs. invoice amount by site & region:** Maps whether higher-cost shipments also carry longer delays across manufacturing sites and regions.
- **Delivery-day distributions by site:** Density and spread plots showing consistency versus tail delays at each manufacturing site.
- **Monthly invoice trends:** Tracks invoice totals over time to catch seasonality and billing spikes.
- **Delivery days vs. invoice amount:** Checks correlation between transit duration and billed cost.
- **Task volume & mode utilization:** Shows where shipment workload concentrates and how modes are split.

### Screenshots & Charts
- `![Assignment 2 — Delay & Cost Charts](path/to/assignment-2-chart.png)`

## Assignment 3: Interactive Power BI Dashboard
Extends the transportation records into `621Assignment3.pbix`, combining `tr_data_22_24.csv`, `site_data.csv`, and `division_data.csv` so stakeholders can filter and compare performance interactively.

- **Site & division cross-filtering:** Slice delivery delays, invoice amounts, and operational metrics by manufacturing site and business division.
- **Executive drill-down:** Move from high-level cost/delay totals down to specific operational segments without rebuilding queries.

### Dashboard Screenshots
- `![Assignment 3 — Power BI Overview](path/to/assignment-3-overview.png)`
- `![Assignment 3 — Site & Division View](path/to/assignment-3-details.png)`

## Repository
- [om-621-assignments](https://github.com/smmittman/om-621-assignments)
