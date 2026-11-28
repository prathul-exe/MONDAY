# MONDAY — Smart Attendance Tracker

**MONDAY** is a full-stack, multi-user Smart Attendance Tracker built with Node.js, Express, Vanilla JavaScript, SQLite/PostgreSQL, and Capacitor for Android. It helps students track per-subject attendance, calculate safe bunk buffers and consecutive classes needed to recover, manage weekly class schedules, and organize academic tasks and deadlines.

---

## Why I Created MONDAY

University attendance rules often require maintaining strict minimum percentages (such as 75% or 80%) across multiple courses with different credit weights and weekly schedules. Standard spreadsheets and generic to-do apps do not calculate how many classes you can safely miss or how many consecutive classes you need to recover after an absence. MONDAY brings attendance math, weekly timetables, and academic deadlines into one focused, mobile-first workspace.

---

## Main Features

- **Multi-User Authentication & Data Isolation**:
  - Registration and sign-in using `bcryptjs` password hashing and `HS256` JWT tokens.
  - Strict per-user scoping across all API endpoints and self-service account deletion (`DELETE /api/auth/me`).
  - Native Android builds store JWT tokens in Android Keystore via `capacitor-secure-storage-plugin`.
- **Attendance Calculation Engine**:
  - Weighted overall attendance (`sum(attended) / sum(total)`).
  - Consecutive classes needed to reach target (`(A + x) / (T + x) >= R`).
  - Safe bunk calculator (`A / (T + x) >= R`, never negative).
  - Future attendance projection & recovery estimates.
- **Subject Management**:
  - Create and edit subjects with custom attendance thresholds, `0–10` credits (including zero-credit courses), weekly class frequency (`1–14`), faculty, and room.
  - Case-insensitive duplicate subject prevention per user (`409 Conflict`).
  - Safe soft-archival (`is_active = 0`) and explicit original-ID restoration (`POST /api/subjects/:id/restore`) preserving attendance history, deadlines, and timetable slots.
- **Attendance Logging & Audit Trail**:
  - 1-tap Attended/Missed quick-marking with rapid-tap submission locks, plus manual entry/editing.
  - Atomic `attendance_audit_log` tracking (`INSERT`, `UPDATE`, `DELETE`) and duplicate `(subject_id, date, start_time)` protection.
- **Weekly Timetable (Mon–Sun)**:
  - 12-hour `h:mm AM/PM` display with 24-hour `HH:mm` internal storage.
  - Duration-proportional multi-row spanning (`rowspan` + `min-height`) for long lab/practical sessions.
  - Supports Lectures, Labs, **Tutorial Hours** (with or without a subject), Seminars, **Custom Timetable Subjects** (stored without cluttering permanent Subjects), Breaks, Lunch Breaks, separate Edit/Delete controls, overlap validation, and `.ics` calendar export.
- **Tasks & Deadlines**:
  - Predefined categories (`Assignment`, `TP / Lab`, `Project`, `Exam / Quiz`, `Reading`) plus **Custom** task types.
  - Duplicate submission prevention, completion toggling, editing, and deletion.
- **Academic Calendar, Holidays & Notifications**:
  - Semester date boundaries, holidays, and automated shortage / low-buffer alerts.

---

## Screenshots

> Screenshots below are design previews from `stitch_monday_student_academic_tracker/`. Replace with updated live app captures as needed.

| Welcome & Auth | Weekly Timetable | Settings & Preferences |
| :---: | :---: | :---: |
| ![Onboarding](stitch_monday_student_academic_tracker/onboarding_welcome/screen.png) | ![Timetable](stitch_monday_student_academic_tracker/weekly_timetable_export_sync_drawer/screen.png) | ![Settings](stitch_monday_student_academic_tracker/settings_preferences/screen.png) |

---

## Download (Android APK)

End users can download the official **Android APK** from the GitHub Releases page:

- **Releases**: [https://github.com/prathul-exe/MONDAY/releases](https://github.com/prathul-exe/MONDAY/releases)

> **Platform Note**: MONDAY currently ships as a web application and a **Capacitor Android APK** (`com.monday.attendance`). There is no Windows `.exe` installer.

---

## Technology Stack

- **Frontend**: Vanilla JS SPA (`public/`), Tailwind CSS (CDN), Space Grotesk / Manrope / Geist fonts.
- **Backend**: Node.js (`>=22.5.0 <25.0.0`), Express, `helmet`, `cors`, `express-rate-limit`, `express-validator`, `bcryptjs`, `jsonwebtoken`, `pg`.
- **Local Database**: SQLite via Node.js built-in `node:sqlite` (`DatabaseSync` with WAL mode and foreign keys).
- **Production Database & Hosting**: PostgreSQL (Supabase) + Render (`render.yaml`), with SQL migrations in `supabase/migrations/`.
- **Mobile**: Capacitor 8 (`@capacitor/android`, `@capacitor/app`, `@capacitor/local-notifications`, `@capacitor/splash-screen`, `@capacitor/status-bar`, `capacitor-secure-storage-plugin`).

---

## Architecture Overview

```text
public/                 Frontend Vanilla JS SPA (components, router, API/auth services)
routes/                 Express API routers (/api/v1/* and backward-compatible /api/*)
middleware/             JWT authentication & configuration validation (HS256)
services/               Pure attendance calculation engine, logger, notification service
database/               SQLite/PostgreSQL abstraction (db.js, pg.js), schema.sql, migrate.js
supabase/migrations/    Production PostgreSQL migrations (001, 002, 003)
android/                Capacitor Android Studio project (com.monday.attendance)
tests/                  Unit + integration test suite (tests/run-tests.js)
```

---

## Installation & Local Development Setup

### Prerequisites
- **Node.js** `22.5.0+` (or `24.x`, `<25.0.0`) and **npm**

### Setup Steps

1. **Clone the repository**:
   ```bash
   git clone https://github.com/prathul-exe/MONDAY.git
   cd MONDAY
   ```
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Configure environment variables**:
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and set a strong `JWT_SECRET` (required on startup).
4. **Initialize the local SQLite database**:
   ```bash
   npm run db:migrate
   ```
5. **Start the development server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Variables (`.env.example`)

| Variable | Local (SQLite) | Production (Render + PG) | Purpose |
| :--- | :--- | :--- | :--- |
| `PORT` | `3000` | Provided by host | HTTP server port |
| `NODE_ENV` | `development` | `production` | Runtime mode & error detail masking |
| `JWT_SECRET` | Required | Required | Secret key for `HS256` JWT signing/verification |
| `JWT_EXPIRES_IN` | `7d` | `7d` | Token lifetime |
| `BCRYPT_ROUNDS` | `12` | `12` | Password hashing cost |
| `DB_CLIENT` | `sqlite` | `postgres` | Database driver selector |
| `DB_PATH` | `./database/attendance.db` | Unused | SQLite file path |
| `DATABASE_URL` | Unused | Required | PostgreSQL connection string |
| `CORS_ORIGINS` | Optional | Recommended | Comma-separated allowed origins (includes `https://localhost` for Capacitor) |
| `TRUST_PROXY` | `false` | `true` | Express `trust proxy` setting behind Render |
| `TEST_DATABASE_URL` | Optional | Never prod | Isolated PostgreSQL URL for `TEST_DB_CLIENT=postgres npm test` |

---

## Database Setup & Migrations

- **SQLite (local)**: `npm run db:migrate` applies `database/schema.sql`. Backups can be created via `npm run db:backup` (saved in `backups/`, gitignored).
- **PostgreSQL (production/Supabase)**: Apply migrations in order from `supabase/migrations/`:
  1. `001_initial_schema.sql` — Core tables, constraints, indexes, and RLS policies.
  2. `002_custom_jwt_alignment.sql` — Aligns schema for Express custom JWT authentication.
  3. `003_revoke_public_role_grants.sql` — Revokes unintended `PUBLIC` / `anon` / `authenticated` role privileges.

---

## Android APK Build Instructions

Detailed instructions are in [`ANDROID_BUILD.md`](ANDROID_BUILD.md). Summary:

1. Verify `PRODUCTION_API_URL` in `public/js/config.js` points to your deployed HTTPS backend.
2. Sync web assets into the Android project:
   ```bash
   npm run cap:sync
   ```
3. Configure signing **outside** Git using a `.jks` keystore and gitignored `android/keystore.properties`.
4. Build the signed release APK/AAB via Android Studio or Gradle:
   ```bash
   cd android
   ./gradlew assembleRelease bundleRelease
   ```
   Upload the resulting release APK as a GitHub Release asset — never commit `.apk`, `.aab`, `.jks`, or `keystore.properties` files.

---

## Testing

- **Run SQLite unit + integration tests**:
  ```bash
  npm test
  ```
- **Run isolated PostgreSQL tests** (requires `TEST_DATABASE_URL` pointing to a dedicated test database, never production):
  ```powershell
  $env:TEST_DB_CLIENT = "postgres"
  npm test
  ```

---

## Security Notes

- `JWT_SECRET` is validated on startup (`middleware/auth.js`) and tokens enforce `HS256`.
- Rate limiting is enabled on `/api/` (`300` req / 15 min) and auth routes (`30` req / 15 min).
- `helmet` CSP headers, strict `user_id` ownership checks, and `network_security_config.xml` (`cleartextTrafficPermitted="false"` except emulator `10.0.2.2`) are enforced.
- Never commit `.env`, `*.db`, `*.jks`, `*.keystore`, or `android/keystore.properties`.

---

## Known Limitations

- **No password recovery in v1.0.0**: Forgot-password email reset is not implemented in this release; users are shown a reminder on the login and registration screens.
- **No Windows desktop binary**: Desktop users can run the web app locally or access a hosted instance via browser.
- **Custom timetable subject names**: Stored inside `timetable_entries.room` using `[CUSTOM:v2:...]` markers to avoid extra schema migrations.

---

## Roadmap

- Password reset / email verification flow.
- Push notification scheduling via FCM.
- Automated Playwright end-to-end UI tests.

---

## Version & License

- **Current Version**: `1.0.0` (`package.json`, `android/app/build.gradle` `versionCode 1` / `versionName "1.0.0"`, `public/js/config.js`). See [`CHANGELOG.md`](CHANGELOG.md).
- **Original Creator & Copyright**: **Prathul P.** (`Copyright (c) 2026 Prathul P.`).
- **License**: **MIT License** — see [`LICENSE`](LICENSE) for the complete license text.
  - Under the MIT License, anyone may use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the software (including for commercial purposes).
  - The original copyright notice (`Copyright (c) 2026 Prathul P.`) and the MIT permission notice must be retained in all copies or substantial portions of the software.
  - Modifying or redistributing the software does not transfer original authorship or copyright ownership of Prathul P.'s original work.

---

## Contributing & Contact

Contributions and bug reports are welcome via [GitHub Issues](https://github.com/prathul-exe/MONDAY/issues) and Pull Requests. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting changes.
