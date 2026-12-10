# Pattern 04 — Exact UUID+Version Cancellation Isolation With Wrong-Version Negative Control

- **Primary Entry**: Entry 1 | **Primary Case**: `04A` | **Related Case**: `None (single-case pattern)`
- **Closest Buyer Requirement**: Procurement/ERP batch cancellation where identical titles and amounts risk cancelling the wrong active record or wrong version.

## Real-World Problem
Norway TED cancellation `00438544-2025` shared title and 65M NOK value with both `00406471-2025` and separate procedure `00436248-2025`.

## Direct Execution & Independent Verification
Matched strictly on root `<ID>-<VersionID>` against `ChangedNoticeIdentifier` via `core_v3`: cancelled ONLY `00406471-2025`, protected separate procedure `00436248-2025`, and rejected wrong-version negative control (`-99`) with 0 false cancellations.

## Scope & Disclosure
Directly verified on 3 raw TED XML files (`DIRECT_RAW_VERIFIED`); read-only, no live portal writes. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
