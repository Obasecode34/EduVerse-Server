# EduVerse — v1 Backend (Auth + Quiz-taking + Scoring)

This is deliberately narrow: registration/login, fetching a quiz, submitting
answers with server-side scoring, and a leaderboard read. No admin CRUD, no
push notifications, no biometrics, no offline sync — those are v2/v3, and
they're additive to this, not a rewrite of it.

## Setup

```bash
cp .env.example .env      # fill in a real MongoDB Atlas URI + two random secrets
npm install
npm run dev
```

Generate strong secrets quickly with:
```bash
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```
Run it twice — once for `JWT_ACCESS_SECRET`, once for `JWT_REFRESH_SECRET`.
They must be different values.

## Seeding data

Nothing is seeded yet on purpose — you need at least one `Subject` document
and a handful of `Question` documents (matching `subject` + `level`) before
`GET /api/quiz` returns anything. A seed script is a natural next step once
you've decided where your actual question bank is coming from.

## What "server-side scoring" buys you

`POST /api/quiz/submit` never trusts a score computed on the device — it
re-fetches the correct answers from the DB and grades the submission itself.
This matters more once you build offline mode: a cached quiz taken offline
must still be graded against this same endpoint when the device reconnects,
not accepted as a pre-computed score from local storage.

## Deploying to Render

- Root directory: point Render at this `server/` folder if it lives inside a monorepo.
- Build command: `npm install`
- Start command: `npm start`
- Env vars: paste in the same keys as `.env.example`, pointing `MONGODB_URI` at Atlas.
- Free tier spins down after inactivity — the first request after idle will be slow (cold start). Fine for testing, worth upgrading before a real launch.

## Admin CRUD (v2)

Every admin route requires a real JWT **and** `role: admin`. There's no
self-service way to become the first admin through the API — that's
intentional, not a bug — so bootstrap it directly:

```bash
# 1. Register a normal account through the app or curl /api/auth/register
# 2. Promote it:
node scripts/makeAdmin.js you@example.com
```

Then, with that account's access token:

```
GET|POST    /api/admin/questions        PATCH|DELETE /api/admin/questions/:id
GET|POST    /api/admin/subjects         PATCH|DELETE /api/admin/subjects/:id
GET|POST    /api/admin/schools          PATCH|DELETE /api/admin/schools/:id
GET|POST    /api/admin/classes          PATCH|DELETE /api/admin/classes/:id
GET         /api/admin/users
PATCH       /api/admin/users/:id/role   { "role": "admin" | "student" }
DELETE      /api/admin/users/:id
```

All list endpoints take `?page=&limit=&search=`. This is genuinely how you
replace the seed script's 5 placeholder questions with real ones — either by
hand through these endpoints, or by writing a bulk-import script that POSTs
to `/api/admin/questions` from a CSV/spreadsheet once you have a real source
lined up.

## Bulk content import (v2)

The realistic path from "someone compiled 500 questions in a spreadsheet" to
a populated database:

```bash
npm run import-questions scripts/sample-questions.csv
```

Export your real question spreadsheet to the same CSV shape (see
`scripts/sample-questions.csv` for the exact columns) and run it against that
file instead. Subjects are matched by name and auto-created if they don't
exist yet — you don't need to pre-create them through the admin API first.

## Push notifications (v2)

```
POST /api/users/push-token          { pushToken }        — any logged-in user, called by the app on login
GET  /api/notifications/me                                — a user's own notifications + all broadcasts
POST /api/admin/notifications/broadcast  { title, body }  — admin only, sends to every registered device
```

Uses `expo-server-sdk` server-side and `expo-notifications` on the client.
**This will not do anything in Expo Go** — SDK 53+ removed remote push
support from Expo Go entirely. You need a development build
(`eas build --profile development` or `npx expo run:ios`/`run:android`)
to actually receive a push token and test this end to end.

## Tests (v3)

```bash
npm install
npm test
```

Uses Jest + Supertest against an in-memory MongoDB (`mongodb-memory-server`,
downloads a real `mongod` binary on first run — needs network access once).
No mocking of the database layer; these hit real Mongoose models.

What's actually being verified, not just claimed:

- `GET /api/quiz` never leaks `correctAnswerIndex` to the client
- A wrong answer is graded wrong **even when the request body lies about it**
  (`isCorrect: true`, a fake `score: 9999`) — the server recomputes from the
  DB and ignores anything the client sent about grading
- The leaderboard reflects the server-computed score, not any client-supplied number
- Login returns the identical error for a wrong password and a nonexistent email
- Every route correctly rejects a missing/invalid token

**I wrote these but could not execute them in this environment** — the
sandbox's network allowlist doesn't include the MongoDB binary download
`mongodb-memory-server` needs on first run. Syntax-checked with
`node --check`, not test-run. Run `npm test` yourself before trusting these
pass; if something's wrong, it's more likely a version mismatch in
`mongodb-memory-server` than a typo, since I never saw a real failure or success.

## Next after this

1. Real content, at real volume, via the CSV import above.
2. A dev build of the mobile app so push notifications are actually testable (Expo Go can't do it).
3. Offline caching and a proper admin UI are still the two things deliberately left undone.
