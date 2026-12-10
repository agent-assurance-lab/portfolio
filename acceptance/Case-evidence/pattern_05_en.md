# Pattern 05 — Cross-System Migration & Master-Data Version-Switch Acceptance

- **Primary Entry**: Entry 2 | **Primary Case**: `05B` | **Related Case**: `05A`
- **Closest Buyer Requirement**: Verifying issue-tracker migrations (Jira -> GitHub) and master-data version releases with unaffected-record invariance.

## Real-World Problem
Apache Arrow migrated `ARROW-18364` to GitHub `#33532` across incompatible status models (`05B`); Italy municipality master switched from 9,941 to 9,939 records (`05A`).

## Direct Execution & Independent Verification
On `05B`, verified bidirectional links, exact title, status vocabulary (`Resolved/Fixed <-> closed/completed`), 2/2 PNG attachment links in GitHub body, and comment-count delta (`3` Jira = `2` pre-migration + `1` post-migration pointer vs `2` GitHub) — explicitly NOT claiming attachment binary parity or GitHub comment-body text verification. On `05A`, verified 9,941->9,939 exact diffs with 9,937 unchanged records.

## Scope & Disclosure
Both `05B` and `05A` directly verified (`DIRECT_RAW_VERIFIED`); `05B` is strictly bounded to 1 record pair and does not verify attachment binaries or GitHub comment bodies. Read-only public-data / isolated sandbox demonstration (not a paid client engagement; independent AI operations; human work hours unmeasured; client authorization remains `pending_client_signoff`).
