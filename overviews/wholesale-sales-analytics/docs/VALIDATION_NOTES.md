# Validation Notes

## Canceled Orders

Canceled orders should be visible, but excluded from completed revenue unless explicitly included.

## Internal Transfers

Internal transfers can inflate revenue if treated like normal customer orders. They should be separately flagged.

## Duplicate Orders

Duplicate order IDs should be grouped into a review list before aggregation.

## Missing Rep

Rows with missing rep names should not silently disappear. They should contribute to a data-quality warning.

## Missing Account

Rows without account names should be routed to review before account-level ranking.

## Date-Range Filters

All dashboard totals should show the active date range so old exports do not look current.

