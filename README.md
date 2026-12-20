# Rendilo: case study

Booking, client history and a digital loyalty card for independent professionals who work by appointment: hair, braiding, barbers, nails, beauty, tutoring, coaching.
A professional picks a preset for their trade, shares one booking link, and their clients book from a phone without creating an account. I designed and built it.

**Live demo:** https://epasporendi.vercel.app (fictional businesses, everything runs in your browser, nothing is sent or charged)

Code is private. A walkthrough of the code is available on request for hiring conversations.

![Demo home: pick a trade, open both sides](docs/screenshots/home_default_desktop.png)

## At a glance

| | |
| --- | --- |
| What | Multi-tenant booking app: public booking page, agenda, requests, clients, loyalty, transactional e-mail |
| Stage | Web version built and tested on a local stack; a hosted, invite-only version exists and is not linked here |
| Core guarantee | Two clients can never hold the same time slot, proven three ways (below) |
| Tests | 519 test declarations in 54 files, 306 of them database integration tests (counted, see below) |
| Backups | Nightly, encrypted, one restore drill recorded |

The public demo is the browser-only mode of the same codebase: fictional data in `localStorage`, simulated payments. The server mode described below (API, database, e-mail, backups) is what this case study is about, and payments are switched off there.

## Key engineering decisions

### 1. No double booking, enforced by the database

- **Problem:** the most expensive bug a booking app can have is two clients turning up for the same slot. An "is it free?" check in application code is a race: two requests read "free" at the same time and both insert.
- **Choice:** three layers. A GiST exclusion constraint on (business, staff, date, time range) for every state that blocks a slot, so Postgres itself refuses an overlap. A transaction-scoped advisory lock per business and date, taken before every booking write. And the slot rules checked inside that lock, so the loser gets a clear "taken" answer.
- **Why:** the constraint alone is already safe, whatever the interleaving. The lock does not add safety: it turns the losers' deadlocks (two inserts waiting on each other) into a clean "this slot was just taken", and it expires stale holds first.
- **Trade-off:** bookings for the same business on the same date take turns, so a rush is bounded by database round trips. I halved the wait by checking the rules once before taking the turn, so obvious losers never queue.

### 2. Every retry returns the first answer

- **Problem:** phones on bad networks resend. A double tap must not create two bookings or two loyalty stamps.
- **Choice:** booking writes and loyalty redemptions take an `Idempotency-Key`. The key is unique per business and stored with a hash of the request body: a replay returns the first result, and the same key with a different body is refused. State changes (approve, cancel, complete) are conditional updates on the current state, so a second tap answers "already done" instead of acting twice. A loyalty credit is keyed by the booking and its completion count.
- **Why:** "it worked twice" is worse than "it failed", and both are worse than a clear "already done".
- **Trade-off:** every write path carries a key and a hash, and the client has to generate keys correctly.

### 3. One HTTP API, rules in a pure package

- **Problem:** I want a native app later without rewriting the business rules, and Next.js Server Actions are internal endpoints a native app cannot call.
- **Choice:** the web app talks to the same versioned JSON API (`/api/v1`) a native app would use. Business rules live in a shared domain package with no React, no `fetch`, no database and no `Date.now()`: the clock and the time zone are arguments. Rules return codes, not sentences, and a message catalog turns them into French or English.
- **Why:** the rules are testable in isolation, the server and the browser apply the same ones, and a future app only needs new screens.
- **Trade-off:** more plumbing than Server Actions for a web-only product: contracts, an API client, error mapping.

### 4. E-mail is queued in the same transaction, under a daily budget

- **Problem:** the e-mail provider's free plan sends 100 e-mails a day. Anonymous sessions cost nothing to create, so anyone could drain the budget with sign-up confirmations and stop booking confirmations from going out.
- **Choice:** every message is a row written in the same transaction as the change that causes it, with a unique dedupe key, so a message exists if and only if its booking committed. A runner claims jobs with `FOR UPDATE SKIP LOCKED`, backs off on failure and passes the job id to the provider as its idempotency key. Account e-mails (confirmations, password resets) have their own share: at most 20 of the 100 a day, 3 per address a day, resets at most 10. Booking e-mails are claimed first, so at least 80 always stay for them. No account e-mail goes out without a redeemed invite code.
- **Why:** the record is the database. E-mail is a channel, and a flood of one kind cannot starve the kind that matters.
- **Trade-off:** the cap is one cap for the whole platform, and over it messages wait (`deferred_quota`) until the next day, in priority order.

### 5. Rules that should not be settings are in the schema

- **Problem:** some things must not be switched on by a misplaced flag: online payments before the legal and provider work is done, promotional e-mail without consent.
- **Choice:** check constraints forbid enabling payments or queuing a promotional message. Turning either on takes a migration, not a setting. Grants carry rules too: append-only tables (events, consent, loyalty ledger, audit) get no UPDATE or DELETE, and every reference between tenant tables is a composite key (business, id), so no row can point into another business.
- **Why:** the database refuses what the product does not do yet, whatever the application code says.
- **Trade-off:** changing my mind costs a migration, which is the point.

### 6. Backups stream straight into encryption

- **Problem:** a nightly backup on CI handles every client's data. The plain dump should never touch a disk, and a leaked CI secret should expose nothing.
- **Choice:** a scheduled workflow takes the database's documented dump (roles, schema, data) and pipes it straight into `age`, encrypted to a public key. Only the public key is in CI. The private key lives in a password manager plus one offline copy. Each run writes a heartbeat row, which also keeps the free database plan from pausing for inactivity.
- **Why:** the backup is useful only to the key holder, and the restore procedure is written and drilled.
- **Trade-off:** losing the private key makes every backup unreadable, with no recovery. The documentation says so in bold.

More decisions are in [docs/decisions.md](docs/decisions.md).

![Agenda in the demo, fictional business](docs/screenshots/agenda_default_desktop.png)

## How it is verified

### The no-double-booking proof

The invariant: for every business, staff member and date, the bookings in a blocking state have pairwise disjoint time ranges.

1. **Model check.** A small explicit-state model checker enumerates every interleaving of 3 or 4 clients (take lock, read, insert with constraint check, commit). I ran it again on 20 Dec 2026. With the protocol the app uses (lock, check, constraint): 0 violations and 0 deadlock states in all four scenarios. With the constraint alone: 0 violations, but 3 to 10 deadlock states per overlapping scenario, which is what the lock removes. A control with neither lock nor constraint finds 3 to 8 violations per overlapping scenario, so the checker can fail.
2. **Concurrency tests on real Postgres.** Integration tests fire concurrent booking requests on separate connections: one wins, the other gets "taken", and a test shows the constraint alone still lets only one through.
3. **Load runs (local only, not in CI).** The real booking function, seeded clients, double sends, late replays and clients who lose and rebook. After each run, SQL checks that there is no overlapping pair, exactly k winners for k slots, no refused time that was actually free, one row per idempotency key, no lost or ghost booking, and 0 deadlocks.

### Tests and gates

- **Counted by me** on the main branch (commit a4d5ba0, 20 Dec 2026): 54 test files with 519 `it`/`test` declarations. 306 of them are integration tests in 20 files that run against a local Postgres rebuilt from the 36 migrations on every run. The domain package has 54, the API contracts 21.
- **Tenant isolation test** reads the table list from the Postgres catalog, not from a hand-written list, so a new table without RLS, without a policy or without a fixture row fails the suite. It also iterates the server's registry of operations, so a new endpoint without an isolation case fails too.
- **Function privileges:** Postgres lets everyone execute a new function by default. Each migration revokes it, and a test fails on any function the public role can run.
- **Order dependence:** a shuffled test mode found six tests that depended on their order. After the fix, 8 shuffled runs passed, against 6 failures in 8 before.
- **Static gates:** typecheck, lint, design tokens up to date, no em or en dash in the text.
- **Baseline:** when I started the server work the prototype had 107 tests in 4 files (from the audit).

### Backups, verified by restore

Drill on 15 Dec 2026, local: backup encrypted to a drill key, restored into a second, blank database. The encrypted files contained no readable SQL or address. All 50 tables in the app and auth schemas had the same row count (except the backup's own log row). Bookings, businesses, clients, the e-mail queue and the accounts had identical checksums. A professional could sign in with their password on the restored copy, a wrong password was refused, and the app's role saw exactly one business's bookings. Backup in about 7 seconds, 0.96 MB encrypted.

<img src="docs/screenshots/booking_public-page_mobile.png" alt="Public booking page on a phone" width="320">

### Code excerpts (generic patterns only)

The exclusion constraint pattern, with generic names (needs the `btree_gist` extension):

```sql
alter table reservations add constraint reservations_no_overlap
  exclude using gist (
    owner_id with =,
    resource_id with =,
    day with =,
    int4range(start_minute, end_minute) with &&
  ) where (state in ('pending', 'confirmed'));
-- an overlapping insert fails with SQLSTATE 23P01, mapped to "slot taken"
```

An isolation test that reads the schema instead of trusting a list:

```ts
const tables = await admin`
  select c.relname as name, c.relrowsecurity as rls
    from pg_class c join pg_namespace n on n.oid = c.relnamespace
   where n.nspname = 'app' and c.relkind in ('r', 'p')`;

it.each(tables.map((t) => [t.name, t]))("%s has RLS on", (_name, t) => {
  expect(t.rls).toBe(true);
});
```

## What is not done yet

- The restore drill against the hosted database is still to do. The recorded drill is local.
- The load runs are local only and their results are not part of CI.
- Nothing stops fake bookings: there is no e-mail check or deposit. The guarantee is "no overlap", not "only real people".
- Rescheduling, account deletion and full data export are designed but not built.
- Payments, SMS, wallet passes and web push are not built. The payment boundary exists in code and schema, with a single "disabled" implementation.
- Provider delivery webhooks (delivered, bounced) and per-business e-mail templates are not built.
- The legal pages are drafts with placeholders, waiting for a lawyer's review.
- Hosting is on a hobby tier, which does not allow commercial use. It changes before the first payment.

![Loyalty card and stamp history, fictional clients](docs/screenshots/loyalty_default_desktop.png)

## Stack

- Next.js 16 and React 19, TypeScript, Tailwind CSS 4, npm workspaces
- Shared packages: domain rules, API contracts, API client
- Postgres on Supabase (EU region): Auth, row level security on every table, accessed with the `postgres` driver as a dedicated non-bypass role, so transactions and exclusion constraints work as plain Postgres
- E-mail through Resend behind a transport interface, queued in the database
- Vitest for unit, integration and load tests; a Python model checker for the booking protocol
- GitHub Actions for the nightly backup, `age` encryption
- Vercel

The interface is in French and English.

Shared to show how I work. Not licensed for reuse.
