# Data Dictionary

| Field | Type | Public Example | Notes |
|---|---|---|---|
| `order_id` | string | `ORD-1001` | Fake order ID |
| `order_date` | date | `2026-04-02` | Synthetic date |
| `account_name` | string | `Harbor Market` | Fake account |
| `rep_name` | string | `Jordan Lee` | Fake rep |
| `product_name` | string | `Citrus Cloud Pack` | Fake product |
| `gross_revenue` | number | `1840.00` | Placeholder revenue |
| `order_status` | string | `completed` | Used for filtering |
| `issue_flag` | string | `missing_rep` | Optional validation warning |

## Aggregations

- Revenue by rep.
- Revenue by account.
- Revenue by product.
- Completed vs canceled orders.
- Rows requiring review.

