<p align="center">
  <a href="https://yoyaflow.ca"><img src="assets/branding/hero.png" alt="YoyaFlow: booking and business management for sports facilities" width="100%"></a>
</p>

# YoyaFlow

**YoyaFlow is a multi-tenant SaaS platform that sports facilities use to run bookings, customers, staff, coaching, events and sales in one place.** It is a commercial product, live and revenue-generating since November 2026. I independently developed it and I operate it in production.

**[yoyaflow.ca](https://yoyaflow.ca)** · [Capabilities](docs/features.md) · [Gallery](docs/gallery.md) · [Architecture](docs/architecture.md) · [Case studies](#technical-case-studies) · [Testing and reliability](docs/testing-and-reliability.md)

| At a glance | |
|---|---|
| **Product** | Booking and business management for indoor golf and other sports facilities |
| **Users** | Owners, front-desk staff, coaches, employees and customers, each with their own portal |
| **Stack** | Java 17, Spring Boot 3, PostgreSQL, React, TypeScript, Stripe Connect |
| **Shape** | Modular monolith, one PostgreSQL database, installable web app |
| **Hard parts** | Double-booking prevention, payment recovery, tenant isolation, safe migrations, offline access |
| **Source code** | Private. This repository documents the product and its engineering |

## Product overview

A sports facility sells time on scarce resources: a bay, a court, a coach. Around that sit memberships, prepaid packages, lessons, events, food and drink, shifts and payroll. Many venues cover this with separate tools and reconcile them by hand.

YoyaFlow puts it on one data model. A booking knows its price, its coach, the package credit that paid for it and the bay it occupies, so the calendar, the till, the coach's schedule and the reports describe the same facts.

It has five surfaces: a public booking site for each venue, and portals for administrators, coaches, employees and customers.

## Commercial traction

- In production since November 2026, running day-to-day reservations at a working sports facility.
- Revenue-generating.
- Developed since October 2025, from first commit to commercial operation in about a year.

Customer details, volumes and revenue are confidential and are not published here.

<a href="docs/gallery.md"><img src="assets/screenshots/admin/calendar.png" alt="Day calendar with bookings, lessons and a holding lane across six simulator bays" width="100%"></a>

<p align="center"><sub>The reservation calendar on a Sunday at a six-bay location. The venue, people and figures in every image are fictional.</sub></p>

## Key engineering achievements

- **Double-booking prevention, tested under load.** Every booking route locks the bays it may use before it reads availability. In November 2026, before launch, I ran scenarios of up to 100 simultaneous requests and created about 30,000 reservations on a disposable rig. No bay was double-booked, no retried request created a duplicate, and no row crossed between businesses.
- **More than three times the booking throughput at one location.** Replacing a location-wide lock with per-bay locks lets bookings of different bays run in parallel. Measured on a test rig with simulated database latency and five concurrent clients.
- **Payments that recover without the customer's browser.** A paid order that cannot be fulfilled is retried or refunded, and an outcome that cannot be proven is flagged for a person. Tested against Stripe's sandbox with replayed, reordered and lost webhooks.
- **Recurring bookings that resume after a crash.** In a test, the server was killed after 16 of 120 dates. After a restart the job resumed and finished with exactly 120 reservations.
- **Upgrades rehearsed with two versions on one database.** In the latest rehearsal, the previous version kept serving without an error while the next one started and migrated the schema, and it could be started again afterwards on the new schema. Production had applied 239 versioned migrations as of 25 December 2026.
- **Rules enforced by tests.** Architecture tests fail when an endpoint of an optional module has no access rule, when an internal identifier appears in the API without review, or when a booking path stops taking its locks.

## Platform capabilities

Modules are configured per business, so each venue uses the ones it needs. The table describes what is built, not what every venue has switched on. Online card payment has been tested in Stripe's sandbox and has not yet taken live customer payments.

| Domain | What it covers |
|---|---|
| **Reservations** | Interactive day calendar, drag-and-drop, automatic bay assignment, maintenance windows, recurring series, walk-ins, holding area, issue tracking |
| **Public booking** | Live availability, guest and account booking, short-lived holds, pay at the venue or by card |
| **Payments** | Stripe Connect checkout, signed webhooks, refunds, automatic recovery of paid orders, disputes, no-show card guarantees |
| **Pricing** | Peak and special-day rates, league rates, member prices, package credits, discount codes |
| **Memberships and packages** | One-time and recurring plans, prepaid session packs, usage ledger, benefits applied at booking |
| **Customers** | Directory, history, notes, walk-in records linked to later accounts by verified email, anonymization of personal data on request |
| **Coaching** | Coach portal, availability, private and group lessons, contracts, earnings |
| **Employees and payroll** | Shift scheduling, availability, time off, shift requests, tips, contracts, pay periods and corrections |
| **Events** | Templates, free and paid registration, capacity, time slots, bay and coach allocation |
| **Restaurant and POS** | Table floor, orders, split checks, menus, taxes, discounts, cash settlement |
| **Analytics** | Revenue, utilization, booking and customer metrics by location and period |
| **Offline access** | Encrypted, read-only schedule on enrolled devices when the connection is down |

The full breakdown is in **[docs/features.md](docs/features.md)**.

## Screenshots and demonstrations

Captured from the running application, on the version of the code that was in production in December 2026, with a fictional venue: two locations, 14 bays, 480 customers and four months of bookings. The figures on the analytics screens are calculated by the application from that data.

### Workflows

<img src="assets/demos/drag-reschedule.gif" alt="A booking dragged to another bay, then a move onto an occupied bay being refused" width="100%">

<sub><b>Drag and drop.</b> Two bookings change bay and save at once. The third move is refused because the bay is taken. (<a href="assets/demos/drag-reschedule.mp4">video</a>)</sub>

<img src="assets/demos/reservation-create.gif" alt="Staff create a booking for a member and apply the member price" width="100%">

<sub><b>Create and price a booking.</b> Staff pick a known customer, book an hour and a half and apply the membership: $97.50 becomes $58.50. (<a href="assets/demos/reservation-create.mp4">video</a>)</sub>

<img src="assets/demos/recurring-series.gif" alt="A weekly series of eight bookings is created in the background" width="100%">

<sub><b>Recurring series.</b> Eight weekly bookings are created by a background job, with a result for every date. (<a href="assets/demos/recurring-series.mp4">video</a>)</sub>

<img src="assets/demos/multi-location.gif" alt="Switching between two locations on the overview, analytics and calendar" width="100%">

<sub><b>Two locations, one account.</b> Overview, analytics and calendar follow the selected location. (<a href="assets/demos/multi-location.mp4">video</a>)</sub>

### Running the business

<table>
<tr>
<td width="50%" valign="top"><img src="assets/screenshots/admin/analytics-trends.png" alt="Analytics with booking coverage, revenue, utilization and reservation trends" width="100%"><br><sub><b>Analytics.</b> How bookings were paid for, with revenue, utilization and volume by week.</sub></td>
<td width="50%" valign="top"><img src="assets/screenshots/admin/reservation-payment.png" alt="Payment panel of a reservation with a membership discount" width="100%"><br><sub><b>Payment on a booking.</b> List price, member benefit, discount code and balance in one place.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/screenshots/admin/maintenance.png" alt="List of reservations affected by a maintenance window" width="100%"><br><sub><b>Maintenance.</b> Affected bookings are shown before a bay goes out of service, with the ones that can move marked.</sub></td>
<td width="50%" valign="top"><img src="assets/screenshots/admin/customers.png" alt="Customer directory with a member profile" width="100%"><br><sub><b>Customers.</b> Directory, membership and booking history.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="assets/screenshots/admin/payroll.png" alt="Open pay period with employee and coach earnings" width="100%"><br><sub><b>Payroll.</b> Employee and coach earnings for the period, taken from shifts, lessons and contracts.</sub></td>
<td width="50%" valign="top"><img src="assets/screenshots/admin/pos-floor.png" alt="Point of sale with open tables and a ticket" width="100%"><br><sub><b>Restaurant and POS.</b> Open tabs, menu and ticket with tax.</sub></td>
</tr>
</table>

### For customers

<table>
<tr>
<td width="42%" valign="top"><img src="assets/demos/customer-booking.gif" alt="A member books a bay on a phone" width="340"><br><sub><b>Booking on a phone.</b> Date, duration, time, member price and confirmation. (<a href="assets/demos/customer-booking.mp4">video</a>)</sub></td>
<td width="58%" valign="top"><img src="assets/screenshots/customer/checkout.png" alt="Booking review with a member discount" width="100%"><br><sub><b>Review before confirming.</b> The server applies the member price. This venue takes payment on arrival.</sub></td>
</tr>
</table>

More screens, including staff scheduling, coaching, pricing and the mobile portals, are in the **[product gallery](docs/gallery.md)**.

## System architecture

YoyaFlow is a modular monolith by choice. A booking can touch availability, coaches, pricing and package balances in one operation, and a single PostgreSQL transaction is the simplest way to keep those records consistent. Stripe cannot take part in that transaction, so card payments are coordinated through saved payment state, idempotency keys and a recovery job.

```mermaid
flowchart TB
    subgraph clients["React + TypeScript PWA"]
        direction TB
        pub["Public booking"]
        portals["Admin · Coach · Employee · Customer portals"]
        off["Offline emergency view"]
    end

    subgraph api["Spring Boot modular monolith"]
        direction LR
        edge["Edge<br/>authentication, tenant scope, module access"]
        domain["Domain modules<br/>reservations, commerce, events, coaching, staff, POS"]
        jobs["Background workers<br/>recurring series, expiry, recovery, email"]
    end

    db[("PostgreSQL<br/>versioned with Flyway")]
    ext["Stripe Connect · WorkOS · Resend"]
    obs["Structured logs · metrics · error reporting"]

    clients -->|"HTTPS / JSON"| edge
    edge --> domain
    domain --> db
    jobs --> db
    domain <-->|"calls and signed webhooks"| ext
    jobs --> ext
    api -.-> obs

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    classDef store fill:#F4F1E6,stroke:#2D573A,color:#1F3D2B
    class pub,portals,off,edge,domain,jobs brand
    style clients fill:none,stroke:#7A9482
    style api fill:none,stroke:#7A9482
    class db,ext,obs store
```

More diagrams, including module boundaries, the reservation and payment lifecycles, and deployment, are in **[docs/architecture.md](docs/architecture.md)**.

## Technical case studies

| Case study | The problem |
|---|---|
| [Preventing double bookings](docs/reservation-concurrency.md) | Many people and several entry points compete for one bay |
| [Coordinating payments and bookings](docs/payment-architecture.md) | Money and bookings live in two systems that can each fail |
| [Tenant isolation](docs/multi-tenancy.md) | Many businesses share one database, and people belong to more than one |
| [Recurring reservations](docs/recurring-reservations.md) | A year of bookings, where some dates will conflict |
| [Offline emergency access](docs/offline-resilience.md) | The internet is down and customers are at the door |
| [Safe schema evolution](docs/safe-deployments.md) | Changing a live database while two versions of the code are running |

## Technology stack

| Layer | Technology |
|---|---|
| **Backend** | Java 17, Spring Boot 3.3, Spring Security, Hibernate 6, JdbcTemplate, Caffeine |
| **Database** | PostgreSQL, Flyway |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, Radix UI, TanStack Query, React Hook Form, Zod, Recharts |
| **Offline** | Service worker (Workbox), IndexedDB, Web Crypto |
| **Payments** | Stripe Connect, Stripe Billing, Stripe Elements |
| **Identity and email** | WorkOS, Resend |
| **Testing** | JUnit 5, Spring Boot Test, real PostgreSQL test clusters, Vitest, Playwright, axe |
| **Operations** | Railway, Vercel, managed PostgreSQL, Sentry and OpenTelemetry (OTLP) instrumentation |

## Testing and operational reliability

A full verification run on 25 December 2026, on the release candidate of that date, executed:

| Suite | Test executions |
|---|---|
| Backend, fast suite (in-memory database) | 5,265 |
| Backend, PostgreSQL 17 suite | 5,287 |
| Frontend (Vitest) | 5,030 |
| Mixed-version upgrade and rollback drill | 18 checks |

These are executions, not distinct tests: ten PostgreSQL test classes each rerun a shared set of payment tests. Not everything passed the first time. Known failures are tracked by name, and a new one has to be explained or fixed before a release. The failures, and what the tests do not cover, are in **[docs/testing-and-reliability.md](docs/testing-and-reliability.md)**.

## My role

I founded YoyaFlow and I am its developer and operator. That covers:

- **Product**: working out how a facility runs, deciding what to build and what to leave out.
- **Architecture**: data model, module boundaries, concurrency and payment design.
- **Full-stack development**: backend, frontend, database and integrations.
- **Quality**: test strategy, concurrency and load rigs, release verification.
- **Operations**: deployments, migrations, monitoring, incident fixes, data import.
- **Business**: branding, website, sales, customer onboarding and support.

## Source code availability

YoyaFlow is proprietary and its source code is private. This repository contains documentation, diagrams and images only. I am happy to discuss the design in more depth in an interview.

© 2025-2026 Oliver Woodruff. All rights reserved. See [LICENSE](LICENSE).
