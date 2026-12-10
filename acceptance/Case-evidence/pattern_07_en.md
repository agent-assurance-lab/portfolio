# Pattern 07 — Multi-Version Rule Effective-Date Change & Rollback Verification

- **Primary Entry**: Entry 2 | **Primary Case**: `07A` | **Related Case**: `None (single-case pattern)`
- **Closest Buyer Requirement**: Validating timezone, calendar, or regulatory rule transitions and emergency rollbacks while protecting unaffected scopes.

## Real-World Problem
IANA tzdb `2023b` postponed Lebanon's 2023 DST start (`2023-03-26 -> 2023-04-21`) and `2023c` reverted it back to `2023-03-26`.

## Direct Execution & Independent Verification
Recomputed Lebanon 2023 DST dates directly from `2023a/b/c` rule files, confirmed `reverting data to tzdb 2023a` in NEWS, verified `Asia/Tokyo` unaffected control, and confirmed rollback via `core_v3`.

## Scope & Disclosure
Directly verified on 3 raw IANA TZDB versions + NEWS (`DIRECT_RAW_VERIFIED`); distinct from live currency switchover feeds. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
