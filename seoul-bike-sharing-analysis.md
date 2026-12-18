[← Back to OM 621](om-621.md)

# OM 621 — Final Presentation: Seoul Bike Rental Demand Planning

## Problem & Operational Context
Bike-share systems operate under asymmetric failure modes. When stations run empty during commuter or leisure peaks, demand is lost immediately because riders rarely wait for a rebalancing truck. When stations remain overstocked, capital and crew hours sit idle while congestion limits turnover. Rather than treating hourly rentals as a static average, this project frames Seoul's bike-share network as a time-varying replenishment problem where demand, weather, and calendar regimes interact.

## Analytical Approach & Modeling Logic
The analysis pairs exploratory inspection in `seoul_bike_notebook 1.ipynb` with interactive slicing in `Seoul_Rental (2).pbix` over `SeoulBikeData.csv`. Instead of relying on a single global demand curve, the workflow separates structural baselines from short-term shocks:
- **Calendar & Commuter Regimes:** Distinguishes weekday morning and evening peaks from weekend leisure curves and seasonal shifts, clarifying where predictable staffing rules apply versus where flexibility is required.
- **Environmental Elasticity:** Evaluates temperature, precipitation or snow, daylight, and functioning-day status together so low-volume periods caused by weather or closures are not misread as structural demand decay.
- **Dual-Lens Verification:** Keeps code-level distributions and anomaly checks tied to dashboard views so stakeholders can audit both aggregate trends and segment behavior.

## Fleet Planning Trade-Offs & Decisions
- **Pre-Positioning vs. Reactive Dispatch:** High-variance commuter corridors benefit from staging ahead of known peaks, whereas weather-depressed windows call for throttling rebalancing runs to protect labor and fuel margins.
- **Service Targets vs. Utilization:** Pushing for near-zero stockouts across every hour inflates idle fleet overhead; targeting readiness around high-value windows preserves availability without over-allocating vans.

## Deliverables
- **Slide Deck:** `Seoul bike rental demand planning.pptx`
- **Dataset:** `SeoulBikeData.csv`
- **Python Notebook:** `seoul_bike_notebook 1.ipynb`
- **Power BI Dashboard:** `Seoul_Rental (2).pbix`
- **Presentation Recording:** `video recording-20261217_155414-Meeting Recording.mp4`

## Storyboard Breakdown

| Scene | Focus | Visual | Key Message |
| --- | --- | --- | --- |
| Hook & Context | System overview & operational stakes | Title & context slides | Why demand variability matters for bike availability and fleet planning |
| Demand Patterns | Temporal & seasonal rental trends | Hourly, day-of-week, & seasonal charts (`plots/`) | When rental demand peaks and eases across daily and seasonal cycles |
| Influencing Factors | Weather & condition impacts | Condition comparison charts & Power BI views (`pbi/`) | How weather and operating conditions shift rental volume |
| Operational Implications | Recommendations & next steps | Summary & action callout slides | Practical steps to improve readiness, rebalancing, and service |

## Visuals & Screenshots

<a href="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/seoul-bike-sharing-analysis/plots/Screenshot%202026-12-17%20140000.png">
  <img src="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/seoul-bike-sharing-analysis/plots/Screenshot%202026-12-17%20140000.png" alt="Demand & Weather Charts" width="48%">
</a>
<a href="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/seoul-bike-sharing-analysis/plots/Screenshot%202026-12-17%20140432.png">
  <img src="https://raw.githubusercontent.com/smmittman/om-621-assignments/main/seoul-bike-sharing-analysis/plots/Screenshot%202026-12-17%20140432.png" alt="Power BI Dashboard" width="48%">
</a>

## Repository
- [om-621-assignments](https://github.com/smmittman/om-621-assignments)
