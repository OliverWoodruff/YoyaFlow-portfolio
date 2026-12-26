# Testing and reliability

[Back to README](../README.md)

The aim is to find the failures that would hurt a venue: a double booking, a lost payment, a leak between businesses, or a deployment that breaks the calendar.

## Layers

| Layer | What it proves |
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

25 December 2026. These are tests **executed** in one run.

| Suite | Executed | Failed in the run | After investigation |
|---|---:|---:|---|
| Backend, fast suite | 5,265 | 7 | 5 already tracked, 2 outdated tests corrected |
| Backend, PostgreSQL 17 | 5,287 | 4 | 2 already tracked, 2 test-interference failures that passed when repeated alone |
| Frontend, Vitest | 5,030 | 1 | Corrected |
| Mixed-version drill | 18 | 0 | |

The backend suites share many tests, so their counts are not additive. TypeScript compiled without errors.

I report failures as well as totals because the release rule depends on them. Every known failure has a name and a reason, and **a release stops for any failure that is not on the list**. Comparing names rather than counts prevents a new defect from hiding behind a fixed one.

## Testing concurrency

Repeating a race a thousand times and hoping is weak evidence. YoyaFlow's race tests pause a transaction at a chosen point, confirm in the database that the competitor is waiting, and then continue. Tests for a locking fix are also run against the old behaviour where practical, to show that they fail without it.

Before launch, a separate rig sent up to 100 simultaneous requests to the packaged application and checked the resulting data for overlaps, duplicates and cross-tenant rows. Results are in [Preventing double bookings](reservation-concurrency.md).

## From branch to production

1. Automated backend, frontend and PostgreSQL suites.
2. Upgrade test and mixed-version drill.
3. A manual pass through the main workflows, following a written checklist.
4. Read-only checks of production data against the release's assumptions.
5. Deployment with health checks, and an overlap between old and new instances.
6. Post-deployment verification queries.
7. A documented rollback procedure for that release.

## Operations

- **Traceability.** Each request has a correlation ID that appears in the response and in the logs.
- **Business signals.** Booking outcomes and payment health are reported as such, as well as errors.
- **Job health.** Every scheduled job is discovered automatically and reported when it is late or stuck.
- **Integrity checks.** A scheduled read-only check looks for overlapping bookings.
- **Privacy.** Logs use route patterns instead of full URLs, and mask personal data and secrets.
- **Isolation.** Monitoring is built so that its own failure cannot affect a booking.

## Known limits

- Load results come from a test rig on a single machine. They show correctness and relative change, not production capacity.
