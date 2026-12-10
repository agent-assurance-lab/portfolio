# Pattern 09 — 537,094-Event Onboarding Log Stage Audit Separating Recorded Stages From Live Activation

- **Primary Entry**: Entry 3 | **Primary Case**: `09A` | **Related Case**: `None (single-case pattern)`
- **Closest Buyer Requirement**: Auditing large operational event logs to separate completed workflow steps from unproven downstream activation.

## Real-World Problem
Banco Bari onboarding log (`537,094` events, `13,388` traces) includes `LeadApproved` (`8,872`), `OnboardingTerminated` (`13,141`), and a separate historical `concept:status` column.

## Direct Execution & Independent Verification
Preserved initial adapter bug (`concept:device` misread as trace ID -> `14,397` traces) in `initial_run/`; revised adapter keyed on `case:concept:name` verified exact `537,094` events & `13,388` traces while refusing to infer live account activation or B2B SaaS go-live.

## Scope & Disclosure
Directly verified on full 537,094-event ZIP (`DIRECT_RAW_VERIFIED`); live account activation and personal risk decisions are explicitly out of scope. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
