# OfficeHours

Academic consultation and appointment booking for students and instructors.
FastAPI + PostgreSQL + SQLAlchemy + Alembic on the backend; React + TypeScript + Vite + Tailwind on the frontend.

> **Status:** this code was written without being run. The sandbox it was authored in had no network access, so
> nothing was installed, started or tested. Only Python syntax was checked. Follow "Verify it" below before trusting it.

## Setup

Requirements: Python 3.11+, Node 20+, Docker (for PostgreSQL).

```bash
cp .env.example .env
# Edit .env: set POSTGRES_PASSWORD, put the same password in DATABASE_URL and TEST_DATABASE_URL,
# set SECRET_KEY (python -c "import secrets; print(secrets.token_urlsafe(48))") and SEED_PASSWORD.

docker compose up -d db            # PostgreSQL 16 (also creates officehours_test)

cd backend
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head               # creates users, time_slots, appointments, notifications
python -m app.seed                 # optional demo data
uvicorn app.main:app --reload      # API on :8000, interactive docs at /docs

# second terminal
cd frontend && npm install && npm run dev      # app on http://localhost:5173
```

Demo logins after seeding: `instructor1@example.edu`, `student1@example.edu` (password = your `SEED_PASSWORD`).

## Upgrading an existing database

If you already ran version 1, just run `alembic upgrade head` again. Migration `0002` adds the approval workflow and notifications and
converts existing appointments (old "booked" becomes "confirmed"). Your data is kept.

## Appointment workflow

1. A student picks a slot and clicks **Request appointment**. The appointment is `pending` and the slot is *held*, so nobody else can request it.
2. The instructor gets an in-app notification (badge + Notifications page, pushed live over a WebSocket), and an email if email is configured.
3. The instructor can:
   - **Confirm**: status `confirmed`, student is emailed.
   - **Propose alternative**: pick another of their *open slots* plus an optional message. Status `proposed`. The student is notified and emailed.
     The student can **accept** (becomes `confirmed`, the original slot is released), **decline** (request closes, both slots are released),
     or go back to the slot list. Nothing changes without the student's acceptance, and the original slot stays held until they answer.
   - **Reject** with an optional explanation: status `rejected`, slot released, student emailed.
4. Either side can cancel a confirmed appointment (a student can also cancel a pending or proposed one). The slot is released and the other side is emailed.
   The instructor marks confirmed appointments `completed`. `rejected`, `cancelled` and `completed` are final.

Double booking is still impossible: requesting a slot does an atomic `UPDATE ... WHERE status='available'`, returns 409 to the loser, and a partial
unique index allows only one live (pending/proposed/confirmed/completed) appointment per slot. Each decision locks the appointment row (`SELECT ... FOR UPDATE`).

## Email (real delivery)

Set these in `.env` (nothing is hardcoded). Use **Resend** *or* **SMTP**:

```
APP_URL=http://localhost:5173
EMAIL_FROM=OfficeHours <no-reply@your-verified-domain.com>
RESEND_API_KEY=re_...            # https://resend.com: verify a domain, create an API key
# or SMTP: SMTP_HOST, SMTP_PORT (587 STARTTLS or 465 SSL), SMTP_USER, SMTP_PASSWORD
```

Restart the backend after editing `.env`. Without a provider the app works normally but sends no email (a warning is logged). Emails are sent after the
request succeeds, and a failed send is logged and never breaks a booking. Mail goes to the address on each account, so use real addresses when testing.
Resend's free test sender can only deliver to your own account email until you verify a domain.

Instructor emails: new request, student cancellation, alternative accepted, alternative declined.
Student emails: confirmed, alternative proposed, rejected, cancelled by instructor, alternative accepted.
(Your update text was cut off at the instructor list, so I inferred those four.)

## Theme

Purple, black and white. Colors live as CSS variables in `frontend/src/index.css`; the dark theme is the `.dark` block there.
The toggle is in the sidebar (and the mobile header and landing page); the choice is remembered in the browser.

## Verify it

```bash
cd backend && pytest -v            # needs the db container running; uses officehours_test
cd frontend && npm run build       # runs the TypeScript type check
```

The suite (about 40 tests) covers registration, login, invalid credentials, role and ownership checks, slot create/edit/cancel,
overlap and invalid-time rejection, search, requests, double-booking (409), 8 concurrent requests (exactly one wins), confirm / propose / accept /
decline / reject / cancel / complete flows and their finality, slot release, in-app notifications and unread counts, the email provider request
(with the network stubbed), WebSocket auth, persistence across an engine restart, dashboards and error handling. Live WebSocket pushes and real email
delivery are not covered by automated tests; check those by hand.
Responsive layout has to be checked by hand in a browser.

## How the important parts work

- **Slots vs appointments.** A slot is `available`, `booked` (meaning held by a live appointment or an open proposal), `completed` or `cancelled`
  (instructor removed it). The appointment carries its own status (see the workflow above).
- **No double booking.** `POST /api/appointments` runs `UPDATE time_slots SET status='booked' WHERE id=:id AND status='available'`.
  Zero rows updated means someone else won, so the API returns 409 and nothing is inserted. The slot update and appointment insert commit in one
  transaction, and `UNIQUE(appointments.slot_id)` backs it up.
- **Authorization is enforced in the API.** Roles are checked per endpoint; ownership is checked per record. Records that belong to someone else
  return 404 so their existence isn't revealed. Passwords are bcrypt-hashed; tokens are signed JWTs.
- **Database inspection for development.** Set `DEV_ADMIN_TOKEN` in `.env`, then call `/api/dev/overview`, `/api/dev/users`, `/api/dev/slots`,
  `/api/dev/appointments` with header `X-Dev-Token: <token>` (`overview` includes consistency checks). Without the token set these routes return 404.
  Adminer runs at http://localhost:8080 (server `db`) for browsing tables and relations. Leave `DEV_ADMIN_TOKEN` empty in any shared deployment.
- **Admin later.** Roles are a column with a check constraint; adding `admin` is a migration plus a `role_required("admin")` dependency.

## API

Interactive docs: `http://localhost:8000/docs`. Routes: `POST /api/auth/register|login`, `GET|PUT /api/auth/me`,
`GET /api/instructors[/departments|/{id}|/{id}/slots]`, `POST /api/slots`, `GET /api/slots/me`, `PUT|DELETE /api/slots/{id}`,
`POST /api/appointments`, `GET /api/appointments/me|/{id}`, `PATCH /api/appointments/{id}/cancel|complete`, `GET /api/stats/me`.

## Not included / known limitations

- Weekly recurring slots, CSV export, profile pictures, email reminders, calendar integration and dashboard charts are not built.
- Alternative times must be one of the instructor's existing open slots (add one on the Slots page first).
- Live notifications use an in-process WebSocket hub, so they work with one server process. With several workers, pushes only reach users connected to the same worker;
  the 30-second poll still updates the badge. A message queue (e.g. Redis pub/sub) would fix that.
- Cancelling or rejecting releases the slot so it can be requested again (this replaces the old rule that cancelled slots were final).
- Appointment details are a dialog, not a separate page. The slot calendar is a week view; there is no month view.
- Two simultaneous slot creations by the same instructor could in theory both pass the overlap check (it is checked in code, not by a database constraint).
- The auth token is kept in `localStorage`; an HTTP-only cookie would be safer against XSS. No login rate limiting.
- Times are naive local times (no per-user time zones); "upcoming" uses the server's clock.
