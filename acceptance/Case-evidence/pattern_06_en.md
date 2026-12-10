# Pattern 06 — Independent Storefront / API Readback Separating Admin or Ticket 'Done' From Live State

- **Primary Entry**: Entry 2 | **Primary Case**: `06A` | **Related Case**: `06B`
- **Closest Buyer Requirement**: Post-import e-commerce QA and API registry acceptance proving live rendered/API state matches approved changes.

## Real-World Problem
Shopify Dev Store 2 CSV price update (`06A`) required independent Playwright DOM/JSON readback across 3 SKUs (incl. leading-zero `00999`); ROR closed ticket `#25164` (`06B`) hid index-4 Cyrillic `U+0430` in live API.

## Direct Execution & Independent Verification
On `06A`, verified 3-way exact match (`before + approval JSON == after CSV == live Playwright DOM/JSON`) with ONLY `TEA-0100` changed (the single case executing a live approval-file check). On `06B`, isolated index-4 `U+0430` via `core_v3.evaluate_character_exact_readback` and held acceptance.

## Scope & Disclosure
`06A` verified on self-owned Shopify dev store (`DIRECT_RAW_VERIFIED_DEV_SANDBOX`, distinct from WordPress 6.9 repro); `06B` directly verified (`DIRECT_RAW_VERIFIED`) with Latin reference strictly diagnostic. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
