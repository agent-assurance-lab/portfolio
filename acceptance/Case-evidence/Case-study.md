# Flagship Case Study — Entry 2 (Change & Migration Acceptance)
## Cross-System Issue-Tracker Migration Acceptance With Bidirectional Link & Status Vocabulary Verification (Apache Arrow, Case `05B`)

> **Scope & Operational Disclosure**: Read-only public-data portfolio demonstration using official ASF Jira REST JSON (`ARROW-18364`) and GitHub Issues REST JSON (`#33532`) — **not a paid client engagement**, and **no writes were made to Jira or GitHub**. All checks were executed via **independent AI operations** (`core_v3` reused with 0 lines changed). **Human work hours are not measured.** Verification is strictly bounded to this 1 fetched record pair (and specifically checks **PNG attachment links** and **comment count**, NOT attachment binary content or GitHub comment-body text). Client sign-off remains `pending_client_signoff`.

---

## 1. What Was Blocked & How Far We Safely Proceeded
- **What was blocked**: During Apache Arrow's migration from ASF Jira to GitHub Issues, verifying migration acceptance requires proving bidirectional ID linkage, exact title preservation, status-vocabulary translation across incompatible tracker schemas, attachment link preservation, and comment-count reconciliation — without overclaiming repo-wide completeness or unverified binary/comment-body parity from a single issue JSON.
- **What was verified & how far we proceeded**: Comparing `arrow_jira.json` (`ARROW-18364`) and `arrow_gh.json` (`#33532`) directly, we verified bidirectional URL/key links in both systems, exact title equality, aligned status vocabulary (`Resolved`/`Fixed`/`done` <-> `closed`/`completed`), `2/2` PNG attachment **links** present in the GitHub issue body, and explained the `3 vs 2` comment-**count** delta via the `1` post-migration pointer comment added in Jira. Repo-wide migration quality, attachment binary file content, and GitHub comment-body text (separate API endpoint) are explicitly held out of scope.

## 2. Primary Public Sources & Agreed Rule
- Legacy Jira Record: [ASF Jira ARROW-18364](https://issues.apache.org/jira/browse/ARROW-18364)
- Migrated GitHub Record: [apache/arrow#33532](https://github.com/apache/arrow/issues/33532)
- **Rule**: Verify bidirectional links, exact title, status-vocabulary mapping, PNG attachment links in issue body, and pre-migration comment count on `ARROW-18364 <-> #33532`; explicitly hold repo-wide claims, attachment binary parity, and comment-body text parity.

## 3. Inline Buyer-Ready Deliverable Sample (Migration Acceptance Table)

| Verification Dimension | ASF Jira (`ARROW-18364`) | GitHub Issues (`#33532`) | Verdict |
|---|---|---|---|
| **Bidirectional Link** | `customfield_12311020` & migration comment -> `.../issues/33532` | Body links back to `ARROW-18364` URL | **PASS** |
| **Title / Summary** | `MIGRATION: Update GitHub issue templates to support bug reports and feature requests` | Exact character match | **PASS** |
| **Status Vocabulary** | `Resolved` (`statusCategory: done`, `resolution: Fixed`) | `closed` (`state_reason: completed`) | **PASS (Vocabulary Mapped)** |
| **Attachment Links** | `2` PNG attachments (`image-2022-11-22-11-53-20-840.png`, `...55-17-106.png`) | `2/2` PNG links present in GitHub issue body | **PASS (Links Only; Binaries Not Fetched)** |
| **Comment Count** | `3` total (`2` pre-migration + `1` post-migration pointer comment) | `2` comments (`comments: 2`) | **PASS (Count Delta Explained; Bodies Not Fetched)** |
| **Repo-Wide / Binary / Comment-Body Scope** | Single record fetched | Single issue JSON (no comments/binary endpoint) | **`HOLD`** — **Owner**: Engineering Migration Lead. **Trigger**: Batch export & comments/binary fetch if full-content sign-off is required. |

- **Technical Recommendation**: `proceed_single_record_migration_acceptance_hold_repo_wide_claim` | **Client Sign-off**: `pending_client_signoff`.

## 4. Bundled Self-Generated Evidence
- Full 7-Stage Direct Verification JSON (`DIRECT_RAW_VERIFIED`): [`evidence/05B_migration_evidence.json`](evidence/05B_migration_evidence.json)
