# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Campus2Air — a Flask web app for university students to coordinate shared rides to the airport. Students enter flight details, and the system matches them with others on the same flight/airport/date.

## Development Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Run locally (SQLite by default)
python app.py
# or: flask run

# `python app.py` serves http://127.0.0.1:8000 (`flask run` uses :5000)
```

There are no tests or linting configured in this project.

## Environment Variables

- `DB_ENGINE` — `sqlite` (default) or `mysql`
- `DATABASE_PATH` — SQLite file path (defaults to `carpool.db`, `/tmp/carpool.db` on Vercel)
- `FLASK_SECRET_KEY` — session secret. Must be set in deployed environments; if missing, a random per-process key is used (sessions won't survive restarts or be shared across serverless instances)
- `FLASK_DEBUG` — enables the Werkzeug debugger for `python app.py` (default on; binds to 127.0.0.1 only)
- `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH` (preferred) or `ADMIN_PASSWORD` — admin panel is disabled unless one of these is set
- `FIREBASE_PROJECT_ID` — Firebase project used to verify ID tokens
- `LEGAL_CONTACT_EMAIL` — address shown in the Terms and Privacy Policy for legal notices, dispute complaints (Terms §26) and privacy requests (default `legal-campus2air@proton.me`; never point it at a public repository)
- `FEEDBACK_URL` (constant in `app.py`, exposed to templates as `feedback_url`) — Google Form behind the "Give Feedback" item in every student ☰ menu
- `ALLOW_SQLITE_FALLBACK` — if MySQL is unreachable, fall back to SQLite (default: on locally, off on Vercel, where requests fail with 503 instead of writing to ephemeral `/tmp`)
- MySQL: `MYSQL_HOST`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_PORT`, `MYSQL_SSL`

## Architecture

**Single-file backend**: The entire backend lives in `app.py` (~2000 lines). It contains the Flask app, database layer, all route handlers, and admin panel logic.

**Deployment**: Vercel serverless via `api/index.py`, which simply imports `app` from `app.py`. All routes are proxied through `api/index.py` per `vercel.json`.

**Database**: `DBAdapter` class in `app.py` abstracts over MySQL (TiDB Cloud) and SQLite. If MySQL is unreachable it either falls back to SQLite (`ALLOW_SQLITE_FALLBACK`, local default) or raises `DatabaseUnavailable`, which the error handler turns into a 503 (Vercel default); the next request retries MySQL. Uses `%s` placeholders for MySQL, `?` for SQLite, with dynamic replacement. Ten tables:
- `carpools` — main ride entries (flight details, contact info, seats, expiration, `share_token` for invite links, `direction`)
- `party_members` — users who joined a carpool (carpool_id + user_email)
- `users` — user profile cache (email, first name + last initial, phone, Terms acceptance). Accounts with no carpool and no sign-in for a year are purged (`INACTIVE_ACCOUNT_RETENTION`)
- `notifications` — dismissible messages (e.g., disband notifications); purged after 90 days (`NOTIFICATION_RETENTION`)
- `carpool_flights` — riders' flight numbers per carpool (no user column, so a flight is never tied to a person); added on join or via `POST /api/carpools/<id>/flights`; `_flights_for()` returns the organizer's flight first. Search by flight code also matches these
- `banned_users` — suspended accounts (purged after 3 years, `SUSPENSION_RETENTION`) (admin-only: Students table → Suspend / Suspended accounts → Unsuspend). Banned users are refused at sign-in and signed out by `block_banned_users`. Kept after a user's data is deleted. There is no user-to-user reporting feature, by design (the Terms say Campus2Air does not take complaints)
- `join_log` — append-only join history for the rolling join limit (pruned after 48h)
- `flight_search_log` — when a user ran a search that included a flight number (no flight number stored), pruned after 24h. Search refuses with 429 after `FLIGHT_SEARCH_LIMIT` (30) such searches per rolling 24h, so nobody can enumerate flight numbers to defeat masking
- `carpool_history` — one row per carpool, kept after the carpool is deleted (flight, airport, date, seats, peak members, outcome: departed/disbanded/abandoned/admin_deleted; no personal data). Written by `_history_open` / `_history_bump_peak` / `_history_close`
- `activity_log` — admin-dashboard events (`signup`, `login`, `created`, `joined`, `left`, `removed`, `transferred`, `disbanded`, `shared`, `departed`, `admin_deleted`) via `_log_event()`; pruned after 180 days (`ACTIVITY_RETENTION`)

**Admin dashboard**: `/admin?days=7|30|90` renders `_admin_dashboard()` (KPIs, per-day series in Pacific time, open carpools with riders, students, past carpools, activity feed). Charts are dependency-free SVG drawn by `static/admin-dashboard.js` from the `dash-data` JSON block

**Authentication**: Two separate auth systems:
1. **User auth** — Firebase-based (client-side), email stored in session via `/auth/firebase-callback`. The session cookie lasts 30 days from the last visit (`PERMANENT_SESSION_LIFETIME`)
2. **Admin auth** — Werkzeug password hash from env vars, session-based with 30-min expiry (checked in `_require_admin`). Both logins share one cookie: login/logout only touch their own keys (`USER_SESSION_KEYS` / `ADMIN_SESSION_KEYS`) and keep the CSRF token, so open tabs keep working. A stale CSRF token gets a "refresh the page" message (API) or a redirect (forms), never a state change

**Flight data**: There is no external flight lookup. Users enter their flight code; the airline name is auto-filled client-side from the `AIRLINE_CODES` prefix map via `/api/airlines/suggest`.

**Frontend**: Server-rendered Jinja2 templates in `templates/` with vanilla JS in `static/`. Key JS files:
- `auth.js` — Firebase auth flow
- `search.js` — carpool search with match scoring
- `join.js` — party join/leave/manage logic
- `theme-global.js` — light/dark mode toggle

**Key patterns**:
- Entries auto-expire at 23:59 UTC the day after the departure date; `_cleanup_expired_entries()` runs at the start of the create/search/details endpoints
- Privacy: other members never receive emails. `/api/my-parties` identifies members by `member_id` (party_members.id) with `is_me` / `is_organizer`; transfer and remove take `new_owner_member_id` / `member_id`. Notifications use `_short_name()` (first name + last initial). Admin `Delete data` (`POST /admin/delete-user`, `_delete_user_data`) handles deletion requests; see `docs/data-requests.md`
- Join limit: a user can join at most `JOIN_LIMIT_COUNT` (2) carpools created by others per rolling 24h (`join_log`); leaving does not refund a join. The admin Students table shows each student's count and a Reset button (`POST /admin/reset-join-limit`, clears their `join_log` rows)
- Trip direction: `carpools.direction` is `to_airport` (campus → airport, the default and what older rows are) or `from_airport` (airport → campus). For `from_airport`, `airport_code` is the arrival airport, the date is the landing date and `planned_departure_time` is when to meet at the airport. Search treats `direction` as a hard filter; UI wording switches via `data-to` / `data-from` attributes
- Trip identity: carpools are headed by their route and date ("UCR → ONT · Fri, Oct 23", `CAMPUS_NAME` / `Trip.CAMPUS`; `_trip_label()` / `Trip.route()` give "UCR → ONT") and color-coded by direction (`.trip-to` blue / `.trip-from` orange, CSS vars `--trip-to` / `--trip-from`, a `.trip-stripe` on cards). Client helpers in `static/trip.js` (`Trip.headline`, `Trip.countdown`, `Trip.compare`); server equivalents `_trip_headline`, `_friendly_date`, `_countdown` (Pacific time) for the invite page. My Carpool sorts soonest first and shows a chip switcher when the user is in 2+ carpools
- Flight number masking: non-members see flights as "UA ••••" (`_mask_flight` / `_visible_flights`) in search results and on the invite page; a search for an exact flight (spaces/case ignored via `_clean_flight_code`) reveals only that flight. Members (search, My Carpool, invite page) and admins see all flights. The Privacy Policy §3 "who can see what" table must match this
- Search: leave time is a hard filter (±`LEAVE_TIME_WINDOW_MINUTES`, 120) and requires a date (400 otherwise); a flight code also requires a date (400), so one query can't test a flight number against every date; other fields add to the match score. Results also return `other_direction_count` (matches skipped only for going the other way) so the page can offer to switch direction
- Flight codes validated against `^[A-Z0-9]{2,3}\d{1,4}[A-Z]?$`; airport codes must be 3 letters; notes ≤500 chars, removal/disband reasons ≤300; departure date must be today (UTC, minus one day of slack) through one year out
- Phone format enforced as `+1 (XXX) XXX XXXX`
- Dates are shown and entered US-style (MM/DD/YYYY). Date fields use `<input type="date" data-us-date>` enhanced by `static/date-input.js` (a MM/DD/YYYY text box + calendar button; the hidden native input keeps the YYYY-MM-DD value), because native date inputs follow the browser's region format
- Invite links: `/c/<share_token>` shows a carpool summary and a join prompt. Tokens are random, created on first `GET /api/carpools/<id>/share-link` (members only) and never included in search/member API responses. Logged-out visitors are sent to login and returned to the invite via `session["post_login_next"]` (only `/c/...` paths are allowed)
- Terms of Service & EULA: text lives in `templates/_terms_body.html` (shown on `/eula`); `docs/campus2air-tos.pdf` is generated from that page (print to PDF), so regenerate it after edits. `TERMS_VERSION` / `TERMS_EFFECTIVE` in `app.py`: sign-in (`/auth/firebase-callback`) is refused with 409 unless the client sends the current `termsVersion` and `ageConfirmed: true` (one login checkbox: "I'm 18 or older and agree…"). The acceptance is written to `users.terms_version` / `terms_accepted_at` / `age_confirmed_at` before the session is set; if that write fails, sign-in fails. Bump the version for material changes so everyone re-accepts, and archive each version's PDF in `docs/terms-archive/`. The Privacy Policy (`templates/privacy_policy.html`) must match what the code does. The Privacy Policy is part of the Terms, so a material Privacy change also needs a `TERMS_VERSION` bump (Terms §28, Privacy §10)
- API endpoints under `/api/`, pages at root paths, admin under `/admin/`
