[← Back to OM 621](om-621.md)

# OM 621 — Assignments 2 & 3: Transportation Cost & Delivery Delay Analytics

## Problem & Operational Context
Transportation managers rarely see cost and service performance as a single trade-off until a budget overrun or late-delivery escalation hits. Invoices arrive on billing cycles that lag physical movement, and raw averages hide whether problems stem from specific manufacturing sites, regions, or shipping modes. Assignments 2 and 3 treat multi-year transportation records (`tr_data_22_24.csv`) as a paired diagnostic workflow—moving from static statistical exploration to interactive executive slicing.

## Assignment 2: Exploratory Data Analysis & Visualizations (Python)
Built in `assignment_2.ipynb` on `tr_data_22_24.csv`, this phase establishes baseline distributions and surfaces outliers before building any reporting layer:
- **Mode & Channel Lag:** Compares average delivery delay across transportation modes to separate chronic slow channels from one-off exceptions.
- **Cost vs. Delay by Site & Region:** Checks whether higher-billed shipments also carry longer transit times across manufacturing sites and regions.
- **Spread & Tail Risk:** Uses delivery-day density and distributions by manufacturing site to contrast predictable lanes against heavy-tail delays.
- **Billing Cadence & Volume:** Tracks monthly invoice totals, delivery days against invoice amounts, shipment task counts by site, and mode utilization to separate seasonal spikes from structural shifts.

### Screenshots & Charts
<a href="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/assignments-2-3/assignment-2/plots/Relationship%20Between%20Delivery%20Days%20and%20Invoice%20Amount.png">
  <img src="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/assignments-2-3/assignment-2/plots/Relationship%20Between%20Delivery%20Days%20and%20Invoice%20Amount.png" alt="Assignment 2 — Delay & Cost Charts" width="65%">
</a>

## Assignment 3: Interactive Power BI Dashboard
Extends the transportation records into `621Assignment3.pbix` by joining `tr_data_22_24.csv`, `site_data.csv`, and `division_data.csv` so stakeholders can test hypotheses on their own rather than requesting ad-hoc exports:
- **Cross-Filtering Across Hierarchy:** Lets users pivot delivery delays, invoice amounts, and operational metrics across manufacturing sites and business divisions.
- **Guided Drill-Down:** Connects portfolio-level totals to site- and division-specific drivers while keeping the underlying table relationships intact.

### Dashboard Screenshots
<a href="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/assignments-2-3/assignment-3/pbi/Screenshot%202026-12-17%20220045.png">
  <img src="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/assignments-2-3/assignment-3/pbi/Screenshot%202026-12-17%20220045.png" alt="Assignment 3 — Power BI Overview" width="48%">
</a>
<a href="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/assignments-2-3/assignment-3/pbi/Screenshot%202026-12-17%20220057.png">
  <img src="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/assignments-2-3/assignment-3/pbi/Screenshot%202026-12-17%20220057.png" alt="Assignment 3 — Delay Analysis & Slicers" width="48%">
</a>
<a href="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/assignments-2-3/assignment-3/pbi/Screenshot%202026-12-17%20220121.png">
  <img src="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/assignments-2-3/assignment-3/pbi/Screenshot%202026-12-17%20220121.png" alt="Assignment 3 — Monthly Cost & 12-Month Forecast" width="48%">
</a>

## Repository
- [om-621-assignments](https://github.com/smmittman/om-621-assignments)
