[← Back to OM 621](om-621.md)

# OM 621 — Assignment 1: Transportation Cost Estimation & Forecasting (Henry Schein)

## Problem & Operational Context
In healthcare distribution, transportation spend is often recognized in accounting long after shipments have moved. Waiting for carrier invoices delays month-end accruals, obscures margin pressure, and forces Supply Chain and Finance to reconcile variances retroactively. This project frames cost estimation as a decision-design problem for Henry Schein: giving leadership a reliable view of unbilled transportation exposure while invoices are still in flight.

## Core Thesis
> "Henry Schein shouldn't have to wait for a transportation invoice to know what its transportation costs are."

## Framework, Discovery & Data Architecture
Rather than jumping straight into a model, the work establishes the organizational and schema foundations required for an accrual-ready pipeline:
- **Who, What, and How:** Clarifies executive ownership, decision horizons, and where estimates replace raw invoice lags.
- **Stakeholder Discovery:** Maps the tension between Finance's close accuracy requirements and Supply Chain's operational visibility into lanes, exceptions, and service levels.
- **Data Schema:** Connects shipment, order, customer, product, transportation, cost, invoice, urgency, contract, status, and volume attributes so unbilled movements can be matched cleanly once billing arrives.
- **Narrative & 6-Panel Storyboard:** Structures a 3-minute executive arc into six visual beats leading to a consolidated forecasting dashboard—moving from the billing-lag problem to reconciliation and variance review.

## KPI & Feedback Loop
- **Total Cost Exposure:** Tracks **Actual Invoiced + Estimated Unbilled** transportation costs so leadership sees both settled and pending obligations.
- **Forecast Error Loop:** Uses `|Actual - Forecast| / Actual` to feed post-invoice actuals back into estimation logic, catching systematic bias by carrier, contract, or urgency tier.

## Visuals & Storyboard Reference
- ![Henry Schein — 6-Panel Storyboard](path/to/assignment-1-storyboard.png)
- ![Henry Schein — Proposed Forecasting View](path/to/assignment-1-dashboard-concept.png)

## Course Repository
- [om-621-assignments](https://github.com/smmittman/om-621-assignments)
