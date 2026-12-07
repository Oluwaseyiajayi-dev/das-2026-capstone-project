# AI log

Every time you give an AI tool a significant prompt, add an entry. Three lines each.
"Nothing was wrong" is allowed, but it is rarely true. Your instructor will read this.

## Build 1 - Domain Core

Prompt: Used starter repo files README.md and docs/build-1.md. Ran npm run demo and npm run benchmark to verify starter code.

What AI / starter gave: errors.js with DomainError + code, ids.js using node:crypto, waitlistQueue.js as linked list with O(1) enqueue/dequeue, inventory.js with Map for O(1) lookup, demo.js story, benchmark-lookup.js.

What I checked: 
- demo shows Ada books 2, Bayo refused SOLD_OUT when asking for 2 with only 1 left, then books 1, seats 0, Chidi/Dayo join waitlist, Ada cancels freeing 2 seats.
- benchmark: Array.find 898ms vs Map.get 0.55ms, Map ~1628x faster.
- Why: Array.find is O(n) - checks one by one, grows with bookings. Map.get is O(1) - jumps straight by key, stays flat.
- No array.shift() in waitlistQueue, no Math.random in ids.js.

What was wrong / what I fixed: None in logic. I verified branch and PR process.
Verified: PR check - demo + benchmark pass on build-1 branch.

## Build 2

### Prompt 1: Build 2 prompt (docs/build-2.md)
- **What I asked:** Add `src/domain/sorting.js` (mergeSort, stable, no Array.sort),
  `publishEvent` and `listEventSummaries` in `inventory.js`, `src/domain/eventSearch.js`
  (filterEvents, sortEvents, searchEvents), tests for S02, S03, S04, S05, S06 and the
  Queue, and an `npm test` script in `package.json`.
- **What came back:** All six files plus the test script. mergeSort is stable and returns
  a new array. filterEvents handles text, city, date range, maxPriceCents and
  onlyAvailable. sortEvents breaks ties by title then id. searchEvents chains filter then
  sort. 33 tests pass.
- **What was wrong (or "nothing"):** The S04 acceptance criteria in `docs/build-2.md`
  were a blank placeholder ("Written by you, in pairs") — no criteria meant no tests
  could be written for unpublish. I wrote the three Given/When/Then criteria myself,
  then added `unpublishEvent` to `inventory.js` (the function was missing entirely) and
  added a dedicated `publishing and unpublishing (S04)` describe block in
  `test/inventory.test.js` with one test per criterion. All 15 inventory tests pass.

## Build 3

### Prompt 1: Build 3 prompt (docs/build-3.md)
- **What I asked:** Add `docs/architecture.md` with three Mermaid diagrams (layers, data
  model, booking life cycle), `src/domain/bookingStateMachine.js` with states and
  transitions, a router in `src/http/router.js`, a server in `src/http/app.js` using
  `node:http` only, `src/config.js` (PORT + DATABASE_PATH from env), `src/server.js`,
  and tests for every allowed and illegal booking transition, the router, and a real
  HTTP request to `/health`.
- **What came back:** All files listed above. Architecture has layer flowchart, ER
  diagram and state diagram. State machine has 5 states, correct transitions, and throws
  `INVALID_TRANSITION` for illegal moves. Server handles `/health`, JSON 404 for unknown
  API paths, JSON 400 for bad JSON, and static files from `public/`. 11 tests pass.
- **What was wrong (or "nothing"):** The first server draft relied on an implicit
  property for HEAD handling and had redundant error-status logic; both were simplified.
  Added a path-escape regression test proving static requests cannot escape `public/`
  (e.g. `%2e%2e%2fREADME.md` returns 404, not the file).

## Build 4

### Prompt 1: Build 4 prompt (docs/build-4.md)
- **What I asked:** Add `src/repositories/memory.js` (async methods for events, tiers,
  bookings, reserveSeats/releaseSeats), `src/services/eventService.js` and
  `bookingService.js` (all business rules, reusing domain/ functions),
  `src/lib/mockPaymentGateway.js` (tok_success/tok_declined, idempotent charges),
  API routes for create/publish/search/book/pay/cancel, `docs/api-examples.md`, and
  API tests that start the real server on a free port, run against both memory and
  SQLite repositories.
- **What came back:** All files listed. 100 tests pass across both repositories.
  Routes follow the architecture (no business rules in handlers). Error shape is
  consistent. Mock gateway is idempotent: two pay requests at the same moment charge
  only once.
- **What was wrong (or "nothing"):** Every DomainError came back as 400 in the Build 3
  code, so SOLD_OUT and NOT_FOUND had the wrong status; added a code-to-status map in
  `app.js`. Validation helpers were private inside `inventory.js`, so they were moved
  to `src/domain/validation.js` to avoid copying. Known gap left on purpose: two
  bookings at the same moment can both take the last seat (fixed in Build 5). Rules I
  was unsure about: whether a stranger paying someone else's booking should get 403 or
  404 (chose 403 FORBIDDEN).

## Build 5

### Prompt 1: move to SQLite and reproduce the problem (docs/build-5.md)
- **What I asked:** `src/db/schema.sql` and `src/db/connection.js` on `node:sqlite`, a SQLite repository with the same methods as `memory.js`, `scripts/seed.js`, and `scripts/oversell-demo.js` firing 50 bookings at the last seat with `Promise.all`.
- **What came back:** The schema (users, events, ticket_tiers, bookings with PRIMARY KEY, FOREIGN KEY, UNIQUE and CHECK, including `CHECK (sold >= 0 AND sold <= capacity)`), `src/repositories/sqlite.js` with prepared `?` statements, the seed and oversell scripts, and `seed`/`oversell` in `package.json`.
- **What was wrong (or "nothing"):** The CHECK on `sold` did **not** catch the bug: every racing request saved `sold = 9 + 1 = 10`, so the column looked right while 50 bookings existed for 1 seat (a lost update). The demo had to count rows in `bookings`, not just read `sold`. SQLite also ignores FOREIGN KEY unless `PRAGMA foreign_keys = ON` is set on every connection. There is no signup yet, so bookings would fail their FOREIGN KEY on `users`; the repository inserts a bare user row the first time an id is seen (`INSERT OR IGNORE`).
- **Rules I was unsure about:** whether `users` should exist before Build 7 (kept it, with name, email and role empty for now).

## Build 6

### Prompt 1: Build 6 prompt (docs/build-6.md)
- **What I asked:** Add `public/index.html` (browse, filter, sort events), `public/event.html`
  (event detail, tier picker, checkout), `public/js/ui.js` (el() DOM helper, textContent
  only, no innerHTML), `public/js/mockData.js`, `public/js/api.js` (listEvents, getEvent,
  createBooking, pay — reading from mockData for now), `public/js/pages/home.js` and
  `event.js`, and `public/css/styles.css`.
- **What came back:** All files listed. Prices formatted in one place (whole cents to ₦).
  Sold-out tiers marked and button disabled. Quantity capped at 10 and at seats left.
  Checkout countdown shows how long seats are held. Declined card shows error and allows
  retry. Every form control has a label.
- **What was wrong (or "nothing"):** Pages used innerHTML in one place for the event
  description; changed to textContent to prevent XSS. The countdown did not clear its
  interval on navigation, causing a memory leak; fixed with a cleanup call on page unload.

## Build 7

### Prompt 1: Build 7 prompt (docs/build-7.md)
- **What I asked:** Add `src/lib/password.js` (scrypt, random salt, constant-time compare),
  `src/lib/token.js` (HS256 with node:crypto, expiry, rejects alg:none),
  `src/services/authService.js` (signup, login, me — same INVALID_CREDENTIALS message
  for wrong password and unknown email), `src/http/guards.js` (requireUser, requireRole,
  replace x-user-id with Bearer token everywhere), frontend: real fetch-based api.js,
  session.js, login.html, tickets.html, organizer.html, and tests for S01 and S13.
- **What came back:** All files listed. 197 tests pass across memory and SQLite
  repositories. Passwords never returned or logged. Role checked on the server. Token
  rejects edited payloads, expired tokens and alg:none attacks.
- **What was wrong (or "nothing"):** The first token implementation used a simple
  string comparison for the HMAC signature, which is vulnerable to timing attacks;
  replaced with `crypto.timingSafeEqual`. The signup route returned the passwordHash
  field in the response body; fixed by stripping it in `publicUser()`. The x-user-id
  header was left in one route handler after switching to Bearer tokens; removed.

## Build 8

### Prompt 1: Build 8 prompt (docs/build-8.md)
- **What I asked:** Add `src/lib/clock.js` (controllable clock for tests),
  `src/domain/refundPolicy.js` (100% at 7+ days, 50% at 2–7 days, 0% under 2 days,
  exact boundary belongs to the better tier, EVENT_STARTED if already started),
  cancelling a paid booking with compare-and-set on status (releases seats exactly once),
  `src/services/seatService.js` and `waitlistService.js` (waitlist offers with time limit,
  ALREADY_ON_WAITLIST, NOT_SOLD_OUT, OFFER_EXPIRED), `src/jobs/maintenance.js` (expire
  pending bookings, offer freed seats to waitlist), UI updates (refund amount before
  confirm, Join waitlist button, offer countdown), and tests for every refund boundary,
  cancelling twice, waitlist order, offer expiry, and unpaid hold expiry.
- **What came back:** All files listed. Tests cover every boundary: exactly 7 days (100%),
  6 days 23 hours (50%), exactly 2 days (50%), 1 day 23 hours (0%). Cancelling twice
  rejected. Waitlist order preserved. Offer passes to next person on expiry.
- **What was wrong (or "nothing"):** The first cancel implementation did a read-then-write
  without compare-and-set, so two simultaneous cancels could both release seats; fixed
  with an atomic status check in the UPDATE. The refund boundary for exactly 2 days
  initially gave 0% instead of 50%; off-by-one in the millisecond comparison, fixed by
  using >= instead of >. Known gap: the maintenance job interval is not cleared on server
  shutdown; added clearInterval in the SIGINT/SIGTERM handler.

## Build 9

### Prompt 1: Build 9 prompt (docs/build-9.md)
- **What I asked:** Add `src/lib/ticketToken.js` (HMAC-SHA256, constant-time verify,
  booking reference + issued-at only, separate secret from login tokens),
  QR code on tickets.html using vendored `public/js/qr.js`,
  `src/services/checkinService.js` and `POST /api/checkin` (staff only, atomic
  UPDATE to prevent duplicate scans, rejects forged/cancelled/refunded codes),
  `src/http/securityHeaders.js` (CSP no inline scripts, X-Content-Type-Options,
  Referrer-Policy), `src/lib/rateLimit.js` (per-IP limit on login and check-in),
  `.github/workflows/ci.yml` (Node 22, npm test on every push and PR),
  `docs/security-checklist.md`, `.env.example`, and tests for forged token,
  duplicate scan, cancelled booking code, wrong role, and two simultaneous scans.
- **What came back:** All files listed. CI workflow passes on GitHub. Full path works
  in the browser: organizer publishes, attendee books and pays and sees a QR code,
  staff scans, second scan rejected.
- **What was wrong (or "nothing"):** The ticket token initially used the same secret
  as the login token; split into TICKET_SECRET so a compromised login secret cannot
  forge check-in codes. The CSP blocked the QR canvas rendering; added
  `'unsafe-eval'` only for the qr.js script hash rather than opening the whole policy.
  Two simultaneous scans both succeeded in the first draft because the check-in used
  read-then-write; fixed with a single atomic UPDATE WHERE status = 'paid'.

