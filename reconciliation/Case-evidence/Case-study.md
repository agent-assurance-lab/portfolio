# Flagship Case Study — Entry 1 (Reconciliation & Exception Resolution)
## Independent SEC XBRL vs. Form 10-K/A Note 2 Restatement Reconciliation (Repligen FY2023, Case `01B`)

> **Scope & Operational Disclosure**: Read-only public-data portfolio demonstration using official SEC EDGAR CompanyFacts XBRL JSON (`repligen_facts.json`) and Repligen's amended Form 10-K/A Note 2 Restatement Tables (`repligen_amended_mirror.txt`, pp. 70–71) — **not a paid client engagement**, and **no writes were made to any live system**. All checks were executed via **independent AI operations** (`core_v3` reused with 0 lines changed). **Human work hours are not measured.** Client sign-off remains `pending_client_signoff`.

---

## 1. What Was Blocked & How Far We Safely Proceeded
- **What was blocked**: Repligen restated FY2023 financials in Form 10-K/A (`0000950170-24-127842`) after separating cancelled customer contracts from remaining unshipped purchase orders. Finance teams need exact line-item deltas independently verified across two separate filing channels (structured XBRL vs. audited Note 2 restatement tables), with currency/unit normalization (`USD thousands -> USD`) and confirmation that unaffected balance-sheet accounts did not drift — without fabricating non-public customer PO subledgers.
- **What was verified & how far we proceeded**: Parsing SEC XBRL CompanyFacts JSON by `(us-gaap tag, period, accession)` AND independently parsing Form 10-K/A Note 2 tables (p. 70 Balance Sheet, p. 71 Statement of Operations) without hardcoded expected values, we reconciled **4/4 items with `$0` residual** after unit normalization (`× 1,000`), and verified **2/2 isolated negative controls** (`+$1,000` shifted amount and USD-vs-thousands unit confusion) saved separately. Non-public customer PO/shipment subledgers are explicitly held.

## 2. Primary Public Sources & Agreed Rule
- Official SEC EDGAR Filings (`CIK 730272`): [Repligen Form 10-K/A (FY2023)](https://www.sec.gov/Archives/edgar/data/730272/000095017024127842/rgen-20231231.htm) · [Repligen Form 8-K](https://www.sec.gov/Archives/edgar/data/730272/000119312524221406/d886256d8k.htm)
- **Rule**: Extract left-hand values from SEC XBRL (`0000950170-24-018809` vs `0000950170-24-127842`) and right-hand values from Form 10-K/A Note 2 tables (pp. 70–71) independently; normalize `USD thousands × 1,000 -> USD`; require exact match on before, after, and delta; prove sensitivity via isolated negative controls; hold non-public customer PO subledgers.

## 3. Inline Buyer-Ready Deliverable Sample (Independent 2-Channel Reconciliation Table)

| Line Item (`us-gaap` Tag) | Period | Original 10-K (`0000950170-24-018809`) | Amended 10-K/A (`0000950170-24-127842`) | Exact Delta (USD) | Independent 10-K/A Note 2 Source (Normalized `×1,000`) | Status |
|---|---|---:|---:|---:|---|---|
| **Total Revenue** (`RevenueFromContractWithCustomerIncludingAssessedTax`) | FY2023 | `$638,764,000` | `$632,362,000` | **`-$6,402,000`** | p. 71 Statement of Operations (`638,764 -> 632,362`, Rev Adj `(6,402)`) | **EXACT MATCH (`$0` residual)** |
| **Income from Operations** (`OperatingIncomeLoss`) | FY2023 | `$54,576,000` | `$47,703,000` | **`-$6,873,000`** | p. 71 Statement of Operations (`54,576 -> 47,703`, Rev `(6,402)` + Other `(471)`) | **EXACT MATCH (`$0` residual)** |
| **Net Income** (`NetIncomeLoss`) | FY2023 | `$41,577,000` | `$35,596,000` | **`-$5,981,000`** | p. 71 Statement of Operations (`41,577 -> 35,596`, Rev `(5,197)` + Other `(784)`) | **EXACT MATCH (`$0` residual)** |
| **Cash & Equivalents — Control** (`CashAndCashEquivalentsAtCarryingValue`) | As of 2023-12-31 | `$751,323,000` | `$751,323,000` | **`$0`** | p. 70 Balance Sheet (`751,323 -> 751,323`, Adj `0`) + `core_v3` invariant check | **PROTECTED / INVARIANT** |
| **Customer PO & Shipment Subledger** | FY2023 | Non-public | Non-public | N/A | Not in public SEC filings | **`HOLD`** — **Owner**: Technical Revenue Accounting. **Trigger**: Client PO/shipment export. |

### Isolated Negative Controls (Saved Separately in `01B_negative_controls.json`)
- **Control 1 (`+$1,000` Shifted Revenue)**: Injected `+$1,000` into restated 10-K/A revenue -> **`exact_reconciliation_pass: false`**, residual `-$1,000` (`XBRL - 10-K/A`) detected.
- **Control 2 (`USD` vs `USD thousands` Unit Confusion)**: Removed `×1,000` multiplier (`multiplier = 1`) -> **`exact_reconciliation_pass: false`**, residual `+$631,729,638` (`XBRL - 10-K/A`) detected.

- **Technical Recommendation**: `proceed_restated_4items_verified_hold_po_subledger` | **Client Sign-off**: `pending_client_signoff`.

## 4. Bundled Self-Generated Evidence
- Independent 4-Item Reconciliation JSON (`DIRECT_RAW_VERIFIED`): [`evidence/01B_reconciliation_evidence.json`](evidence/01B_reconciliation_evidence.json)
- Separate Isolated Negative Controls JSON (2/2 detected): [`evidence/01B_negative_controls.json`](evidence/01B_negative_controls.json)
