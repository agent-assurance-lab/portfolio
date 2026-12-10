# Pattern 08 — Blind Label-Separated AI Evaluation & Policy-Conflict Gatekeeping

- **Primary Entry**: Entry 2 | **Primary Case**: `08A` | **Related Case**: `08B`
- **Closest Buyer Requirement**: Evaluating AI model outputs or customer-facing chatbots without leaking ground-truth labels or legal conclusions into the evaluator.

## Real-World Problem
MT-Bench (`08A`, 3,355 real human-judged pairs) and Air Canada bereavement chatbot (`08B`) require blind separation of labels/verdicts from inputs before scoring.

## Direct Execution & Independent Verification
Physically split `winner` labels on all 3,355 MT-Bench rows and tested a naive character-length-ratio baseline, which agreed with human judgment only 51.68% of the time (1,734/3,355) — demonstrating why naive proxy metrics cannot serve as a ship gate (51.68% is the naive baseline rate, NOT system or ship-gate accuracy). On `08B`, a blind AI evaluator independently detected the 90-day retroactive policy conflict and escalated to human ops.

## Scope & Disclosure
Directly verified (`DIRECT_RAW_VERIFIED` / `DIRECT_RAW_VERIFIED_BLIND_SPLIT`); `08A` is unrelated to GPT-4o production rollback; `08B` does not re-run Air Canada's retired chatbot. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
