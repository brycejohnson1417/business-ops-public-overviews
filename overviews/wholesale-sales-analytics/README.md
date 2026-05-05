# Wholesale Sales Analytics Public Overview

This is a redacted public overview of a wholesale sales analytics dashboard. It describes the workflow and architecture using synthetic data only.

## Product Problem

Wholesale teams often receive sales/order exports that are accurate but hard to act on. Operators need fast answers about revenue, rep performance, account activity, product movement, and exceptions without manually reworking spreadsheets every time.

## What The System Does

- Accepts a redacted or synthetic order export.
- Normalizes rows into accounts, reps, products, order dates, and revenue metrics.
- Produces dashboards for revenue by rep, account, product, and time period.
- Highlights exceptions such as missing fields, unusual totals, and duplicate/conflicting records.
- Exports summaries for review.

## Architecture Notes

- CSV/XLSX parser with schema validation.
- Data normalization and aggregation layer.
- Dashboard UI with charts, tables, and filters.
- Export/report generation path.
- Optional validation report for suspicious rows and missing fields.

## Data And Privacy Boundary

Public examples must use synthetic sales data.

Do not publish:

- Real customer/account names.
- Real invoices, orders, or revenue totals.
- Vendor-specific raw export formats if they expose private workflow details.
- Screenshots from real operational dashboards.
- Internal sales strategy, account segmentation, or rep performance details.

## Public Materials

- [Architecture diagram](docs/ARCHITECTURE.md)
- [Synthetic sample dataset](data/synthetic_orders.csv)
- [Data dictionary](docs/DATA_DICTIONARY.md)
- [Dashboard screenshots with fake accounts](docs/SYNTHETIC_DASHBOARD.md)
- [Validation notes](docs/VALIDATION_NOTES.md)

## Synthetic Visuals

These examples use fake accounts, fake reps, fake products, and placeholder revenue.

![Synthetic analytics dashboard](assets/synthetic-analytics-dashboard.svg)

![Analytics pipeline](assets/analytics-pipeline.svg)

## Suggested Public Copy

> A redacted technical overview of a wholesale sales analytics workflow that converts messy order exports into validated, action-oriented dashboards.
