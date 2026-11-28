# Changelog

All notable changes to **MONDAY – Smart Attendance Tracker** are documented in this file.

## [1.0.0] – Initial Public Release

### Added
- Full-stack Vanilla JS SPA and Node.js/Express backend (`/api/v1/*` with backward-compatible `/api/*` aliases).
- Multi-user JWT authentication (`HS256`), `bcryptjs` password hashing, strict per-user isolation, and self-service account deletion (`DELETE /api/auth/me`).
- Attendance Calculation Engine: weighted overall attendance, consecutive classes needed to reach target, safe bunk calculator, and future projections.
- Subject management: creation, editing (including credits `0–10` and weekly class frequency), duplicate prevention (`409`), soft-archival preserving attendance/deadlines/timetable history, and explicit original-ID restoration (`POST /api/subjects/:id/restore`).
- Attendance logging: 1-tap quick marking with rapid-tap locks, manual entry/editing, duplicate `(subject_id, date, start_time)` protection, and `attendance_audit_log`.
- Weekly timetable (Mon–Sun) with 12-hour `h:mm AM/PM` display, duration-proportional multi-row spanning (`rowspan` + `min-height`), Lecture/Lab/Seminar/Break/Lunch slots, **Tutorial Hour** (subject-optional), **Custom Timetable Subjects** (stored with versioned `[CUSTOM:v2:...]` markers), overlap validation, separate Edit/Delete controls, and `.ics` export.
- Tasks & Deadlines management with predefined and custom task types, duplicate prevention, and completion toggling.
- Academic calendar, holidays, and automated attendance shortage notifications.
- SQLite local persistence (`node:sqlite`), PostgreSQL support (`database/pg.js`), and Supabase SQL migrations (`001`, `002`, `003`).
- Capacitor Android project (`com.monday.attendance`, `versionCode 1`, `versionName "1.0.0"`) with Android Keystore token storage (`capacitor-secure-storage-plugin`), adaptive launcher icons, and HTTPS network security configuration.
- Automated unit and integration test suite (`tests/run-tests.js`).
- Open-source release under the **MIT License** (`Copyright (c) 2026 Prathul P.`).
