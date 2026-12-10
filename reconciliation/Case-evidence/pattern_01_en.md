# Pattern 01 — Financial Restatement Reconciliation Across SEC XBRL & Form 10-K/A Tables

- **Primary Entry**: Entry 1 | **Primary Case**: `01B` | **Related Case**: `01A`
- **Closest Buyer Requirement**: Post-restatement or post-ERP financial tie-out across filings, SEC accessions, unit conversions, and unaffected balance-sheet controls.

## Real-World Problem
Repligen restated FY2023 financials in Form 10-K/A (`01B`) across SEC accessions while Cash remained unchanged; Sangoma Q1–Q3 FY2026 PDFs ($50,818k + $51,450k + $50,995k = $153,263k) required YTD and Q4 MD&A tie-out (`01A`).

## Direct Execution & Independent Verification
Independently parsed SEC XBRL (`repligen_facts.json`) and Form 10-K/A Note 2 tables (pp. 70–71) on `01B`, normalized USD thousands -> USD, reconciled all 4 items (Total Revenue -$6,402,000; Operating Income -$6,873,000; Net Income -$5,981,000; Cash $751,323,000 unchanged), and verified 2 isolated negative controls (+$1k shift & unit confusion). On `01A`, verified Q1–Q3 PDF totals against Q4 HTML. Held non-public customer PO/contract subledgers.

## Scope & Disclosure
Both `01B` and `01A` directly verified (`DIRECT_RAW_VERIFIED`); customer PO/contract subledgers are non-public and explicitly held. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
