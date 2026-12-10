# Pattern 02 — 350,000-Row Store-Level Hourly Stockout & Sales Reconciliation

- **Primary Entry**: Entry 1 | **Primary Case**: `02A` | **Related Case**: `None (single-case pattern)`
- **Closest Buyer Requirement**: Large-scale retail Parquet/CSV reconciliation verifying hourly stockout arrays against published daily summary columns.

## Real-World Problem
Daily stockout counts (`stock_hour6_22_cnt`) and sales totals (`sale_amount`) must match underlying 24-hour arrays across 350,000 store × product × day rows.

## Direct Execution & Independent Verification
Executed a full-table DuckDB 1.4.2 scan over all 350,000 rows, confirming 350,000/350,000 exact hourly stockout count matches (0 mismatches) and sales-sum alignment.

## Scope & Disclosure
Directly verified (`DIRECT_RAW_VERIFIED`) on public Dingdong Parquet; Magento MSI reservation/shipment ledger reproduction is explicitly outside scope. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
