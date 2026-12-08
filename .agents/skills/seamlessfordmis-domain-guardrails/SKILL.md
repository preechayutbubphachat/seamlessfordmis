---
name: seamlessfordmis-domain-guardrails
description: >-
  Enforce the 14 non-negotiable hospital screening business rules of
  SeamlessFordMIS across all editions (web-laravel, FastAPI backend, Next.js
  frontend, and Desktop SQLite). Use when modifying CID validation, Thai date
  parsing, multi-sheet target-group ingestion, person matching, history
  reconciliation, result generation, or export logic.
---

# SeamlessFordMIS Domain Guardrails

Non-negotiable hospital screening and data-integrity rules extracted from `project_architecture.md`, `docs/validation-rules.md`, `docs/matching-rules.md`, `docs/production-safety.md`, and `web-laravel/docs/W0_W2_SCOPE.md`. These invariants apply to **every edition** (`web-laravel/`, `backend/`, `frontend/`, Desktop SQLite).

## 1. Identifier & Date Normalization

- **Exact 13-digit Thai CID:** Validate exact 13 digits with the Thai DOPA check digit (`web-laravel/app/Services/CidValidator.php`, `backend/app/utils/`). Never guess or synthesize missing identifiers.
- **Preserve raw before normalize:** Always persist `raw_cid` / `raw_person_identifier` alongside `normalized_cid` / `normalized_person_identifier`.
- **Distinct failure categories:**
  - `invalid_identifier` (malformed or failed check digit) and `missing_identifier` (blank/absent) MUST remain visible and MUST NEVER be silently counted as `no_selected_history` / `no_history`.
  - Non-Thai or insufficient identity must remain in its own category (`outside_target_scope` / `needs_review`).
- **Thai Buddhist Era (BE) dates:** In `backend/app/utils/dates.py`, string dates with year >= 2500 must be converted to CE (`year - 543`, e.g., `13/03/2569` -> `2026-03-13`) before parsing so pandas/SQLite/MariaDB never drop them as `NaT` / `NULL`. Invalid or missing dates must never be used for latest-date calculation.

## 2. Staging-First Import & Multi-Sheet Target Groups

- **Staging before production:** Never merge invalid staging rows into production tables silently. Invalid and duplicate rows (`duplicate_in_job` marked as `warning`) must stay visible in staging with row-level validation status.
- **Read every file and every sheet:** Target group workbooks must inspect all sheets using conservative classification (`target_group_roster`, `target_group_screening_history`, `target_group_other_context`, `unknown_sheet_type`). Unknown sheets are flagged for review, never guessed.
- **Target-group-side history is valid evidence:** Valid screening history found in any sheet of a target group file is secondary evidence. If the main disease screening DB has no record but the target group file has valid evidence for a selected service, classify as `target_group_file_only` — **never** `no_history_found` / `ยังไม่เคยตรวจ`.
- **Content-based deduplication:** Duplicate upload detection uses stable content SHA-256 (`FileHashService`), never filename, path, or mtime.

## 3. Matching & History Reconciliation Precedence

Follow this strict precedence order with **zero aggressive fuzzy matching**:

1. `identifier_exact` — Primary rule (exact normalized 13-digit CID).
2. `name_exact_secondary` — Fallback only when identifier match is absent; may never override an exact identifier match.
3. `needs_review` / `review_required` — Mandatory whenever a name maps to multiple identities or identity evidence is ambiguous. Never auto-resolve ambiguity.
4. `not_found` — Valid identifier with no matching history.

## 4. Result Generation, Provenance & Export Invariants

- **1 person = 1 visible row:** Consolidate multi-row/multi-sheet evidence so the visible result table has one row per person while retaining full provenance (`source_file_name`, `source_sheet_name`, `source_row_no`, `match_method`, `match_confidence`).
- **Selected-service latest date only:** `latest_relevant_date = MAX(visit_date)` strictly over events matching the user's currently selected diseases/services (combining main DB + target-group history).
- **Summary arithmetic invariant:**
  ```text
  valid_identifier_people = total_target_people - invalid_identifier_people
  people_with_selected_history + people_without_selected_history = valid_identifier_people
  coverage_percent = valid_identifier_people == 0 ? 0 : (people_with_selected_history / valid_identifier_people) * 100
  ```
- **Honest UI & export parity:**
  - Never display fake progress percentages or fake successful import states (PDF uploads remain staged / needs-review until explicitly synced).
  - Export must read stored results matching the current `selected_service_hash` and `source_set_hash` — never recompute with a different formula or export stale results.

## 5. Pre-Change Verification Checklist

- [ ] Does the change preserve raw values, provenance, and staging visibility for invalid/duplicate rows?
- [ ] Are `invalid_identifier` and `missing_identifier` excluded from `no_selected_history` and `coverage_percent` denominator?
- [ ] Is fuzzy matching absent and ambiguous identity routed to `needs_review`?
- [ ] Are target-group-file history rows counted as valid secondary evidence (`target_group_file_only`)?
- [ ] Do tests use synthetic CIDs (valid DOPA check digit) only, with zero real patient data?
