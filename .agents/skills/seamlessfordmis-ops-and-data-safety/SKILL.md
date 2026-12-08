---
name: seamlessfordmis-ops-and-data-safety
description: >-
  Apply SeamlessFordMIS PDPA data-safety rules, Git privacy hygiene, offline
  Docker/Windows Installer backup-and-upgrade safeguards, PostgreSQL-to-SQLite
  portability constraints, and legacy database migration guardrails. Use when
  editing deployment scripts, .gitignore, migrations, installer configs, or
  desktop SQLite code.
---

# SeamlessFordMIS Operational & Data Safety

PDPA and hospital operational safeguards consolidated from `docs/INSTALLER_DATA_SAFETY.md`, `docs/DATA_PRIVACY_GIT_TRACKING_AUDIT.md`, `docs/legacy-db-migration-strategy.md`, `docs/production-safety.md`, and `project_architecture.md`.

## 1. Git Privacy & Secret Hygiene (Zero Patient Data in Git)

- **Never stage or commit:**
  - Real hospital files: `data/*.xlsx`, `data/*.XLS`, `data/*.xls`, `data/*.csv`, `data/uploads/`, `data/targets/`, `data/exports/`, `data/reports/`, `data/backups/`, `11068_DKTP*.xlsx`
  - Databases & runtime state: `*.db`, `*.sqlite`, `*.sqlite3`, `*.db-wal`, `*.db-shm`, `*.db-journal`, `logs/`, `*.log`, `uploads/`
  - Secrets & builds: `.env`, `.env.*` (except `.env.example`, `.env.offline.example`, `frontend/.env.example`), `backend/config/settings.json`, `launcher/*.exe`, `frontend/out/`
- **Allowed synthetic fixtures:** Only synthetic test fixtures (generated with synthetic DOPA-valid CIDs) under `tests/fixtures/` or `backend/tests/fixtures/desktop_local/` and `data/README.md`.
- **Verify before every commit:**
  ```powershell
  git status -sb
  git ls-files data
  ```
  `git ls-files data` must contain **only** `data/README.md`.

## 2. Windows Installer & Offline Ops Rules (`offline/`)

- **Installer contains zero patient data or live `.env`:** Generates a random 20-character `POSTGRES_PASSWORD` per machine at install time.
- **Upgrade-safe `.env`:** If `.env` already exists during reinstall/upgrade, NEVER overwrite or regenerate it so existing PostgreSQL volumes remain accessible.
- **Safe Uninstall:** Uninstaller may stop Docker containers and remove `app/` + shortcuts, but MUST NEVER delete Docker volumes (`seamlessfordmis_*`), `data/backups/`, or `logs/`.
- **Permanent deletion guard:** Destructive cleanup remains named `offline/danger-remove-all-data.bat.example` / `.sh.example` (must be manually renamed before execution) and requires 3-step confirmation (`YES` -> `DELETE ALL PATIENT DATA` -> 10s countdown) plus written hospital management approval.
- **Backup policy:** Run `offline/backup.bat` (or `pre-update-backup.bat`) before upgrades. Backups must stay inside the hospital network — never upload to public cloud storage.

## 3. PostgreSQL ↔ SQLite Portability (`backend/` & Desktop Edition)

When maintaining shared Python/SQLAlchemy code across LAN Server (PostgreSQL) and Desktop Local (SQLite):

- **SQLite PRAGMAs:** Enable `journal_mode=WAL`, `foreign_keys=ON`, `synchronous=NORMAL`. Never share a single SQLite file over a network share for multi-user writes (use LAN Server Edition instead).
- **Avoid PostgreSQL-only constructs:** No native `JSONB` operators, `ARRAY`, unabstracted `ILIKE`, native-only `UUID`, or non-portable `server_default` / partial indexes. Prefer string UUIDs, text JSON serialized in Python, and Python-side normalization.
- **Verify Desktop SQLite suite:** Run `scripts/run_desktop_sqlite_tests.bat` (or `.sh`) and `backend/run_tests.bat`.

## 4. Legacy Database Migration Guardrail

- **Do not run `alembic upgrade head` blindly** against the legacy `seamlessfordmis` PostgreSQL database — it is not on the same migration lineage as `backend/alembic/versions/`.
- Always follow `docs/legacy-db-migration-strategy.md` and `docs/legacy-migration-runbook.md` (take a full backup first, verify schema lineage, and test on a restored copy before touching production).
- **Frontend Next.js recovery:** If Next.js reports missing chunk errors in `frontend/`, run `npm run dev:clean`.
- **Backend health checks:** Verify `GET /health` and `GET /api/system/status` after any service restart or migration.
