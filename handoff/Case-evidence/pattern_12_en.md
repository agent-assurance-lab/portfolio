# Pattern 12 — Blind-Split Financial Complaint & Compliance Evidence-Pack Handoff

- **Primary Entry**: Entry 3 | **Primary Case**: `12A` | **Related Case**: `None (single-case pattern)`
- **Closest Buyer Requirement**: Structuring compliance/ombudsman handoff packs separating facts, missing/confidential evidence, and authorized decision owners.

## Real-World Problem
UK Financial Ombudsman Service decisions `DRN-5910852` (Monzo CIFAS/DSAR) and `DRN-5994980` (TSB AML/confidential evidence) require clean handoff without making individual KYC rulings.

## Direct Execution & Independent Verification
Physically separated published facts from Ombudsman final conclusions; blind AI operator built structured handoff packs identifying Monzo's CIFAS evidence/DSAR gaps and TSB's confidential AML evidence boundary with `individual_kyc_decision_made: false`. Senior-management approval boundaries are documented from the primary decision text (not executed against a live approval store).

## Scope & Disclosure
Directly verified (`DIRECT_RAW_VERIFIED_BLIND_SPLIT`); individual customer KYC/AML acceptance decisions and confidential evidence reconstruction are strictly out of scope. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
