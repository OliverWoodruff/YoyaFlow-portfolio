# Testing and reliability

[Back to README](../README.md)

The aim is to find the failures that would hurt a venue: a double booking, a lost payment, a leak between businesses, or a deployment that breaks the calendar.

## Layers

| Layer | What it checks |
|---|---|
| **Unit and service tests** | Pricing, eligibility, scheduling and payroll rules |
| **PostgreSQL integration tests** | Real locking, constraints, triggers and migrations, on disposable PostgreSQL 17 clusters |
| **Race tests** | Specific interleavings, with one transaction paused while another runs |
| **Tenant isolation tests** | One business acting on another's records; no internal identifiers in responses |
| **Architecture tests** | Structural rules, checked together with the ordinary tests |
| **Frontend tests** | Components, workflows, form safety, financial inputs |
| **Browser tests** | Complete journeys in Playwright, including the offline application and accessibility checks |
| **Provider tests** | Real Stripe sandbox payments, webhooks and refunds |
| **Upgrade drills** | Two application versions on one database, then rollback |

## Latest full run

25 December 2026, on the release candidate of that date. These are test **executions**, not distinct test cases.

| Suite | Executed | Failed in the run | After investigation |
|---|---:|---:|---|
| Backend, fast suite | 5,265 | 7 | 5 already tracked, 2 outdated tests corrected |
| Backend, PostgreSQL 17 | 5,287 | 4 | 2 already tracked, 2 test-interference failures that passed when repeated alone |
| Frontend, Vitest | 5,030 | 1 | Corrected |
| Browser, main application (Playwright) | 188 | 8 | Already known: outdated tests with fixed dates or the old sign-in |
| Browser, offline application (Playwright) | 60 | 13 | 12 outdated steps corrected, 1 timeout. All passed when repeated |
| Mixed-version drill | 18 checks | 0 | |

Ten of the PostgreSQL test classes inherit the same set of about 265 payment tests, and each runs them again. Roughly half of the 5,287 executions are repeats of that kind. TypeScript compiled without errors.

I report failures as well as totals because the release rule depends on them. Known failures are listed by name, and **a failure that is not on the list has to be explained or fixed before the release goes on**. Comparing names rather than counts prevents a new defect from hiding behind a fixed one.

## Testing concurrency

Repeating a race a thousand times and hoping is weak evidence. YoyaFlow's race tests pause a transaction at a chosen point, confirm in the database that the competitor is waiting, and then continue. Tests for a locking fix are also run against the old behaviour where practical, to show that they fail without it.

In November 2026, before launch, a separate rig sent up to 100 simultaneous requests to the packaged application and checked the resulting data for overlaps, duplicates and cross-tenant rows. Results are in [Preventing double bookings](reservation-concurrency.md).

## From branch to production

1. Automated backend, frontend and PostgreSQL suites, run by script.
2. An upgrade test, and the mixed-version drill for larger schema changes.
3. A manual pass through the main workflows, following a written checklist.
4. Read-only checks of production data against the release's assumptions.
5. Deployment with health checks, and an overlap between old and new instances.
6. Post-deployment verification queries.
7. A documented rollback procedure for that release.

## Operations

- **Traceability.** Each request has a correlation ID that appears in the response and in the logs.
- **Business signals.** Booking outcomes and payment health are reported as such, as well as errors.
- **Job health.** Every scheduled job is discovered automatically and reported when it is late or stuck.
- **Integrity checks.** A scheduled read-only check looks for overlapping bookings and reports them. It does not repair them.
- **Privacy.** Logs use route patterns instead of full URLs. Personal data and secrets are kept out, with masking as a second layer.
- **Isolation.** Monitoring runs outside booking transactions, so that its own failure should not affect a booking.

## Known limits

- Load results come from a test rig on a single machine. They show how the system behaved in those scenarios and how it changed, not production capacity.
- Passing race tests are strong evidence for the cases they cover. They do not prove that no other race exists.
- Payment results come from Stripe's sandbox. No live customer card payment has been processed yet.
- The mixed-version drill uses a small test database.
