---
name: seamlessfordmis-laravel-import-rbac
description: >-
  Develop, audit, and test the active Laravel Web Server Edition in
  web-laravel/. Covers the D7/D8 versioned target-group import pipeline, D9
  preview expiration, D10 source error export, single-sheet XLSX parsing,
  bounded history reconciliation, B1 fail-closed route RBAC, and
  deidentified_internal_v1 export disclosure policy.
---

# SeamlessFordMIS Laravel Import, Export & RBAC Engineering

Active primary development track lives in `web-laravel/` (Laravel 13.8, PHP 8.3, MariaDB/SQLite, `phpoffice/phpspreadsheet`, `league/csv`, PHPUnit 12.5). Do not break D7/D8/D9/D10, B1 RBAC, or W12 disclosure contracts when adding features.

## 1. Key Service Map (`web-laravel/app/Services/`)

- **Validation & Hashing:** `CidValidator.php`, `FileHashService.php`, `Audit/AuditLogger.php`
- **Source Import (CSV + single-sheet XLSX):** `Import/CsvPreviewParser.php`, `Import/StreamingCsvParser.php`, `Import/XlsxSourceParser.php`, `Import/ImportPreviewService.php`, `Import/SourceImportService.php`, `Import/SourceImportErrorExportService.php`
- **D7/D8 Target-Group Versioning & Idempotency:**
  - `Import/ImportContentObjectRegistrationService.php` (content-addressed SHA-256 registration)
  - `Import/TargetGroupImportRequestIdempotencyService.php` (request idempotency)
  - `Import/TargetGroupCanonicalJobOwnershipService.php` (D8-B canonical job ownership)
  - `Import/TargetGroupVersionAllocationService.php` & `Import/TargetGroupFileVersionDeclarationService.php` (corrected-file candidate declaration)
  - `Import/TargetGroupFileVersionActivationService.php` (D7 successor acceptance preflight + atomic version activation/supersession)
- **Review, Reconciliation & Results:** `Review/TargetGroupReviewService.php`, `History/HistoryReconciliationService.php`, `Result/ResultGenerationService.php`
- **W12 De-identified Export:** `Export/ExportDisclosurePolicy.php`, `Export/ExportService.php`, `Export/ExportCsvWriter.php`, `Export/DownloadPrivateCsvArtifact.php`

## 2. Import Contracts (D7 / D8 / D9 / D10 / Privacy)

1. **Preview-before-commit with expiration (D9):** Preview tokens/records must expire cleanly; `commitPreview` must reject expired previews instead of committing stale uploads.
2. **Idempotency & canonical ownership (D8 / D8-B):** Deduplicate file payloads via content SHA-256, guard duplicate submission requests with idempotency keys, and bind execution strictly to canonical job ownership before D7 activation.
3. **Atomic version activation (D7):** Candidate file versions must pass successor acceptance preflight before atomically activating and superseding the previous active version.
4. **Source error export (D10) & privacy error hardening:** Error exports (`GET /imports/source-files/{job}/errors`) and validation/parser exceptions (`SourceImportController`, `XlsxSourceParser`) must never leak raw patient PII, file system paths, or stack traces in user-facing error responses.

## 3. Fail-Closed RBAC (B1 / W12.4)

- Every operational route in `web-laravel/routes/web.php` MUST be protected by `['auth', 'permission:<exact.dotted.name>']`.
- Permission names are exact lowercase dotted strings registered idempotently in `web-laravel/database/seeders/SystemPermissionSeeder.php` (e.g., `import.source.preview`, `import.source.commit`, `import.targetgroup.review.approve`, `export.generate`, `export.download`).
- **Fail closed:** Empty, unknown, mixed-case, wildcard, substring, malformed, or DB-error permission checks MUST deny access. **No administrator bypass exists.**
- Authentication stays minimal: `GET /login`, `POST /login` (rate-limited: 5 failures/min per normalized email + IP), `POST /logout` (POST only). No public registration, password reset, remember-me, default credentials, or external redirect input.

## 4. De-identified Export Policy (W12.1 / W12.5)

- Current authorized policy is strictly `ExportDisclosurePolicy::VERSION = 'deidentified_internal_v1'` with 10 deterministic allowlisted columns (`export_sequence`, `result_category`, `review_status`, `latest_history_date`, `latest_history_source`, `evidence_source_count`, `provenance_available`, `selected_service_keys`, `target_group_job_id`, `result_generation_job_id`).
- **Reject whole selection on prohibited/unknown fields:** Any request containing CID, name, birth date, address, phone, raw payload, full provenance JSON, storage path, or `review_reason` MUST throw `DomainException` — never silently strip fields.
- Persist `generated_filename` (server-generated only), `mime_type`, `byte_count`, and `sha256` on `export_jobs`.
- Identified export (CID/name) is **not authorized** without a separate governance gate.

## 5. Verification Commands

Run from `web-laravel/`:

```powershell
cd web-laravel
php artisan test
```

Targeted suites after touching specific subsystems:

```powershell
php artisan test tests/Feature/TargetGroupRouteAuthorizationB1Test.php tests/Feature/PermissionMiddlewareTest.php
php artisan test tests/Feature/TargetGroupD7ActivationD8BIntegrationTest.php tests/Feature/TargetGroupImportRequestIdempotencyTest.php
php artisan test tests/Feature/XlsxSourceImportTest.php tests/Feature/PreviewCommitContractTest.php tests/Feature/SourceImportErrorExportTest.php
php artisan test tests/Feature/HistoryReconciliationIntegrationTest.php tests/Unit/ExportDisclosurePolicyTest.php
```

> On Windows, if PhpSpreadsheet hits temp-directory permission issues during PHPUnit, set `$env:TEMP` and `$env:TMP` to an isolated `web-laravel/storage/framework/testing` folder.
