# Pattern 03 — Promotional Pricing History vs. Advertised & Comparison-Price Reconciliation

- **Primary Entry**: Entry 1 | **Primary Case**: `03A` | **Related Case**: `03B`
- **Closest Buyer Requirement**: Retail promotional pricing compliance audit joining actual sales price histories against advertised prices and prior 'Was' comparison periods.

## Real-World Problem
Coles (`03A`, Bragg & Colgate: 2 SKUs, 7 periods) and Woolworths (`03B`, Oreo: 1 SKU, 3 periods) required joining agreed-facts sales histories against advertised promo and comparison 'Was' prices independently of duration recomputation.

## Direct Execution & Independent Verification
Joined Agreed Facts CSVs with separate judgment-representation specs, evaluating `days_match`, `advertised_price_match`, and `comparison_price_period_match` separately and separating factual price reconciliation from the Court's legal ruling. Reconciled the advertised and comparison prices for 2/2 sampled Coles products ([Federal Court judgment](https://www.judgments.fedcourt.gov.au/judgments/Judgments/fca/single/2026/2026fca0598), [475–478] and [483–486]) and 1/1 Woolworths product (`[2026] FCA 1855 §§599-602`). The wrong-price control failed even though the date checks passed. A shifted period was held because the required history row could not be linked.

## Scope & Disclosure
Directly verified on limited selected SKUs (`DIRECT_RAW_VERIFIED_LIMITED_SAMPLE`); does not extrapolate to all 14 Coles tickets or 12 Woolworths products, nor live WooCommerce/Magento repro. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
