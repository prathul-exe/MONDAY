# Contributing to MONDAY — Smart Attendance Tracker

Thank you for your interest in contributing to **MONDAY**! Please follow this workflow to keep the codebase secure, clean, and reliable.

---

## Contribution Workflow

1. **Fork the repository** on GitHub:
   `https://github.com/prathul-exe/MONDAY`
2. **Clone your fork locally**:
   ```bash
   git clone https://github.com/<your-username>/MONDAY.git
   cd MONDAY
   ```
3. **Install dependencies**:
   ```bash
   npm install
   ```
4. **Configure local environment variables**:
   ```bash
   cp .env.example .env
   ```
   Set a local `JWT_SECRET` in `.env` (never commit `.env`).
5. **Run database migrations and start the app**:
   ```bash
   npm run db:migrate
   npm run dev
   ```
6. **Create a feature branch**:
   ```bash
   git checkout -b fix/short-descriptive-name
   ```
7. **Run tests and syntax checks before committing**:
   ```bash
   npm test
   ```
   If you have an isolated PostgreSQL test database configured via `TEST_DATABASE_URL`, also verify:
   ```powershell
   $env:TEST_DB_CLIENT = "postgres"
   npm test
   ```
8. **Commit and open a Pull Request**:
   - Push your feature branch to your fork and open a Pull Request against `main`.
   - Describe what changed, why, and which tests you ran.

---

## Coding & Security Expectations

- **Never commit secrets or artifacts**: Do not commit `.env`, database files (`*.db`, `*.sqlite`), `backups/`, `logs/`, `*.apk`, `*.aab`, `*.jks`, `*.keystore`, or `android/keystore.properties`.
- **Enforce ownership & authentication**: Every user-scoped route must use `authenticate` and filter queries by `req.user.id`.
- **Preserve SQLite & PostgreSQL compatibility**: Use `?` placeholders compatible with `database/pg.js` and avoid breaking `supabase/migrations/`.
- **Keep calculations pure**: Place attendance formulas in `services/attendance-engine.js` and `public/js/services/attendance.js`.
- **Write regression tests**: Add unit or integration coverage in `tests/run-tests.js` for bug fixes and new behavior.
- **Licensing & contribution terms**: Contributions to MONDAY are submitted under the project's **MIT License** ([`LICENSE`](LICENSE)), without any separate Contributor License Agreement (CLA). By submitting a pull request, you confirm that you have the right to contribute the submitted work under the MIT License, and you agree to preserve all existing copyright and license notices.
