# Sweety — Blood Glucose Tracker

Sweety is a full-stack blood glucose tracking web application built for diabetes patients to record up to **4 daily readings (mg/dl)**, view **daily, month-to-date, and previous-month reports**, and generate **AI-powered 30-day insights** with automatic local rule-based fallback.

## Features

- **Polished Splash Experience:** A 5.5-second animated Framer Motion splash screen with Sweety's SVG drop icon, shown once per browser session and skippable with a click or keypress.
- **Secure Authentication:** Registration and login with bcrypt password hashing, JWT Bearer auth, lowercase email normalization, show/hide password toggles, inline validation errors, and automatic logout on `401`.
- **Dashboard:** Summary cards (Latest Reading, Today's count out of 4, 7-Day Average), add-reading form, paginated readings table with edit modal and delete confirmation, and informational **Low / Normal / High** labels.
- **Strict Validation (Backend + Frontend):** Enforces whole numbers between `40` and `600` mg/dl, non-future dates, unique time slots per date, and a maximum of 4 readings per day—with identical rules on both create and edit.
- **Reports:** Date picker with **Daily**, **Month-to-date**, and **Monthly** (full previous month, including January → December of previous year) tabs, stat cards, date range badges, Daily slot readings list, and an interactive **Recharts** line chart.
- **AI Insights:** Server-side integration with the Anthropic API over the user's last 30 days of readings, with timeout handling, rate limiting (`10 requests/hour/user`), non-medical-advice guardrails, and an automatic local rule-based fallback when the API key is missing, the request fails, or fewer than 5 readings exist.
- **Healthcare-Grade UI:** Calm white and soft blue/teal palette, skeleton loaders, toast notifications, smooth page transitions, error boundary, 404 page, responsive layout, and accessible labels/focus states.

## Tech Stack

- **Frontend:** React (Vite), React Router, Tailwind CSS, Framer Motion, Recharts, Lucide Icons
- **Backend:** Node.js, Express, Zod, JWT, bcrypt, Helmet, CORS, express-rate-limit
- **Database:** PostgreSQL 16 (via `docker-compose.yml`, raw SQL migrations, `pg` driver)
- **Testing:** Jest, Supertest (isolated `sweety_test` database)

## Quick Setup (3–4 Commands)

```bash
cp .env.example .env
docker compose up -d
npm run setup
npm run dev
```

Open the app at **http://localhost:5173** (API runs on **http://localhost:5000**).

> **Windows PowerShell:** Use `Copy-Item .env.example .env` instead of `cp .env.example .env`.

### Root npm Scripts

| Command | Description |
| :--- | :--- |
| `npm run setup` | Installs dependencies for root, `server`, and `client`, runs DB migrations, and seeds demo data |
| `npm run dev` | Starts both Express API (`5000`) and Vite client (`5173`) concurrently |
| `npm run seed` | Runs the idempotent database seed script |
| `npm run test` | Runs the Jest + Supertest integration suite against `TEST_DATABASE_URL` |
| `npm run build` | Builds the production client bundle into `client/dist` |

## Environment Variables

See `.env.example` for the full template:

| Variable | Required | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | Yes | PostgreSQL connection string for development/production |
| `TEST_DATABASE_URL` | Recommended | Separate PostgreSQL database for Jest tests (defaults to `DATABASE_URL` if unset) |
| `JWT_SECRET` | Yes | Secret used to sign and verify JWT access tokens |
| `JWT_EXPIRES_IN` | No | Token lifetime (default: `7d`) |
| `PORT` | Yes | Backend API port (default: `5000`) |
| `CLIENT_URL` | Yes | Allowed frontend origin(s) for CORS (comma-separated) |
| `ANTHROPIC_API_KEY` | No | Server-side Anthropic API key for AI Insights (never sent to client) |
| `ANTHROPIC_MODEL` | No | Optional Anthropic model override (default: `claude-3-5-haiku-latest`) |

## Running Server, Client, and Tests

- **Both together:** `npm run dev`
- **Server only:** `npm --prefix server run dev` (production: `npm --prefix server start`)
- **Client only:** `npm --prefix client run dev` (production build: `npm run build`)
- **Tests:** `npm test` (uses `sweety_test` database and automatically runs migrations before tests)

## Seed Data & Demo Login

Run `npm run seed` to create (idempotently) a demo patient account with realistic readings spanning the **previous month and current month** (leaving 1 slot open today so you can immediately test adding a reading):

- **Email:** `demo@sweety.app`
- **Password:** `Demo@1234`

## API Summary

All endpoints except `/api/health`, `/api/auth/register`, and `/api/auth/login` require `Authorization: Bearer <token>`. Every error responds with `{ "error": { "message": "...", "field": "..." } }`.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Health check |
| `POST` | `/api/auth/register` | Register user (lowercases email, min 8 char password) |
| `POST` | `/api/auth/login` | Login user (rate-limited) |
| `GET` | `/api/auth/me` | Return authenticated user profile |
| `GET` | `/api/readings?page=&limit=` | List authenticated user's readings with pagination |
| `GET` | `/api/readings/summary?date=` | Dashboard summary (latest, today's count / 4, 7-day avg) |
| `GET` | `/api/readings/:id` | Fetch a single reading owned by the user |
| `POST` | `/api/readings` | Create a reading (validated) |
| `PUT` | `/api/readings/:id` | Update a reading (validated, excluding self) |
| `DELETE` | `/api/readings/:id` | Delete a reading owned by the user |
| `GET` | `/api/reports/daily?date=YYYY-MM-DD` | Daily stats + slot-ordered readings |
| `GET` | `/api/reports/month-to-date?date=YYYY-MM-DD` | 1st of month through selected date (inclusive) + daily series |
| `GET` | `/api/reports/monthly?date=YYYY-MM-DD` | Full previous month (Jan → Dec prev year) + daily series |
| `POST` | `/api/ai/insights` | 30-day AI summary with local fallback (10 req/hr/user) |

### Validation Rules & Exact Error Messages

| Rule | Message |
| :--- | :--- |
| Missing glucose value | `Please enter a glucose value.` |
| Not an integer between 40 and 600 | `Value must be between 40 and 600 mg/dl.` |
| Duplicate slot on the same date | `You already have an {slot label} reading for this date.` |
| More than 4 readings on a date | `You can add only 4 readings per day.` |
| Future date | `Date cannot be in the future.` |

## Notes & Assumptions

- **Timezone handling:** `reading_date` is stored as a PostgreSQL calendar `DATE` (`YYYY-MM-DD`). The `pg` driver's OID `1082` parser is configured to return raw `YYYY-MM-DD` strings so dates never shift across timezones. "Today" (for the future-date check and default query dates) uses the server's local calendar date formatted as `YYYY-MM-DD`.
- **Month-to-date range:** Month-to-date is **inclusive** of the selected date (`YYYY-MM-01` through `YYYY-MM-DD`).
- **Validation precedence on full days:** Because the database has 4 enum slots and a unique `(user_id, reading_date, slot)` constraint, a day with 4 existing readings checks the daily limit (`>= 4`) **before** duplicate-slot uniqueness so both `"You can add only 4 readings per day."` and `"You already have an {slot label} reading for this date."` are clearly reachable.
- **Duplicate slot message format:** Uses the exact template `"You already have an {slot label} reading for this date."` with display labels `Morning Fasting`, `After Breakfast`, `After Lunch`, and `After Dinner`.
- **Informational status badges:** `Low` (< 70 mg/dl), `Normal` (fasting 70–99 mg/dl, post-meal 70–140 mg/dl), and `High` (> 99 fasting / > 140 post-meal) are general informational indicators only and are not medical advice.
- **AI fallback:** When `ANTHROPIC_API_KEY` is unset, Anthropic returns an error or times out (12s), or fewer than 5 readings exist in the last 30 days, the backend computes a deterministic rule-based summary locally so the page never breaks.
- **Migrations on start:** The server automatically runs pending SQL migrations from `server/src/db/migrations/` on startup and records them in `schema_migrations`.
- **What I would improve with more time:** Add CSV/PDF export for doctor visits, customizable target glucose ranges per user, refresh-token/HttpOnly cookie session handling, Redis-backed rate limiting for multi-instance deployments, and Playwright end-to-end browser tests in CI.

