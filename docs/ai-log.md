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
- **What I asked:** The Build 4 prompt: an in-memory repository, event and booking services, a mock payment gateway, the API routes, `docs/api-examples.md` and API tests that start the real server.
- **What came back:** `src/repositories/memory.js`, `src/services/eventService.js`, `src/services/bookingService.js`, `src/lib/mockPaymentGateway.js`, `src/http/routes.js`, wiring in `src/server.js`, an error-code-to-status map in `src/http/app.js`, `docs/api-examples.md` and `test/api.test.js`.
- **What was wrong (or "nothing"):** In the Build 3 code, every DomainError came back as 400, so `SOLD_OUT` and `NOT_FOUND` would have had the wrong status; added one code-to-status map in `app.js`. The validation helpers lived privately inside `inventory.js`, so reusing them meant moving them to `src/domain/validation.js` rather than copying. Known gap left on purpose: two bookings at the same moment can both take the last seat (Build 5). *(My own review: add what you find when you read the code.)*
- **Rules I was unsure about:** whether `venue` is required (kept optional, as in Build 2); whether a stranger paying someone else's booking should get 403 or 404 (chose 403 `FORBIDDEN`); added `unpublish`, `GET /api/events/:id` and `GET /api/bookings/:reference`, which the prompt did not list but S04 and the curl examples need.

## Build 5

### Prompt 1: move to SQLite and reproduce the problem (docs/build-5.md)
- **What I asked:** `src/db/schema.sql` and `src/db/connection.js` on `node:sqlite`, a SQLite repository with the same methods as `memory.js`, `scripts/seed.js`, and `scripts/oversell-demo.js` firing 50 bookings at the last seat with `Promise.all`.
- **What came back:** The schema (users, events, ticket_tiers, bookings with PRIMARY KEY, FOREIGN KEY, UNIQUE and CHECK, including `CHECK (sold >= 0 AND sold <= capacity)`), `src/repositories/sqlite.js` with prepared `?` statements, the seed and oversell scripts, and `seed`/`oversell` in `package.json`.
- **What was wrong (or "nothing"):** The CHECK on `sold` did **not** catch the bug: every racing request saved `sold = 9 + 1 = 10`, so the column looked right while 50 bookings existed for 1 seat (a lost update). The demo had to count rows in `bookings`, not just read `sold`. SQLite also ignores FOREIGN KEY unless `PRAGMA foreign_keys = ON` is set on every connection. There is no signup yet, so bookings would fail their FOREIGN KEY on `users`; the repository inserts a bare user row the first time an id is seen (`INSERT OR IGNORE`).
- **Rules I was unsure about:** whether `users` should exist before Build 7 (kept it, with name, email and role empty for now).

### Prompt 2: fix it
- **What I asked:** Reserve seats with one atomic UPDATE and use the changed-row count; add `test/oversell.test.js`; show the demo before and after.
- **What came back:** `reserveSeats` and `releaseSeats` in both repositories, `bookingService.book` using `reserveSeats` instead of read-check-write, `cancel` using `releaseSeats`, and the oversell test. Demo before: 50 succeeded, 59 bookings for 10 seats. After: 1 succeeded, 49 `SOLD_OUT`, 10 bookings for 10 seats.
- **Why a lock variable or a second check does not work:** A second check reads the same stale number, because every request can read before any of them writes; checking twice only makes the gap smaller, not gone. A lock variable lives in one Node process, so a second server process (or a script writing to the same database) never sees it, and a forgotten unlock after an error blocks every later booking.
- **What was wrong (or "nothing"):** If saving the booking failed after the seat was taken, the seat stayed taken forever; added a `releaseSeats` in a `catch`. I checked that the test fails without the fix by putting the Build 4 lines back: all 4 oversell tests failed, then passed again with the fix. Known gap for Build 8: two cancel requests at the same moment could both pass the status check (refunds must release seats exactly once).

