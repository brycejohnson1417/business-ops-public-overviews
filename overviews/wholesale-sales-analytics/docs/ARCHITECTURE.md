# Architecture Diagram

```mermaid
flowchart LR
  Export["Synthetic CSV/XLSX export"]
  Parse["Parser"]
  Validate["Validation report"]
  Normalize["Normalize rows"]
  Aggregate["Aggregate metrics"]
  Dashboard["Dashboard"]
  Summary["Exportable summary"]

  Export --> Parse
  Parse --> Validate
  Parse --> Normalize
  Normalize --> Aggregate
  Aggregate --> Dashboard
  Validate --> Dashboard
  Dashboard --> Summary
```

## Public Boundary

- Inputs are synthetic.
- Dashboard totals are placeholders.
- Vendor-specific private export formats should be generalized before publishing.
- The validation layer is shown because analytics without data-quality checks can be misleading.

