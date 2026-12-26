# Architecture

[Back to README](../README.md)

YoyaFlow is a **modular monolith**: one Spring Boot application, one PostgreSQL database and one React application that serves every portal. The diagrams here are simplified, and leave out details that matter only for security or operations.

## Why a monolith

One booking may check hours, lock a bay, check a coach, price the time and consume a package credit. All of it must succeed or none of it. In one database that is a transaction. Across services, each of those steps would need its own coordination and compensation logic, which is a high price for a small team at this scale.

### Where the transaction ends

A PostgreSQL transaction covers YoyaFlow's own records. It cannot include a charge or refund at Stripe.

| Step | How it is kept consistent |
|---|---|
| Booking, price, benefits used, balance owed or paid at the venue | PostgreSQL transactions. The changes that make up one booking commit together or not at all |
| Creating a payment or refund at Stripe | Outside any database transaction. The intent is committed first, then the call is made with an idempotency key |
| Recording that a card payment succeeded | Its own PostgreSQL transaction, committed before fulfilment, so a failed fulfilment cannot erase the fact that the customer paid |
| Fulfilling a paid order | One PostgreSQL transaction for the booking, purchases and benefits |
| Anything interrupted between those steps | A recovery job reads the saved state, asks Stripe what happened, then retries, refunds or flags the order |

So a card payment and its booking are brought into agreement over time. They are never one atomic change.

The cost of a monolith is that boundaries can erode. YoyaFlow keeps them with automated architecture tests rather than with network calls.

## System overview

```mermaid
flowchart LR
    subgraph browser["Browser"]
        app["React application<br/>public booking and four portals"]
        sw["Service worker<br/>and encrypted local store"]
    end

    subgraph hosting["Application hosting"]
        cdn["Static hosting<br/>and CDN"]
        svc["Spring Boot application"]
    end

    pg[("PostgreSQL")]

    subgraph providers["External providers"]
        direction TB
        stripe["Stripe Connect<br/>payments"]
        workos["WorkOS<br/>identity"]
        resend["Resend<br/>email"]
    end

    cdn --> app
    app <--> sw
    app -->|"JSON API"| svc
    svc --> pg
    svc --> stripe
    svc --> workos
    svc --> resend
    stripe -.->|"signed webhooks"| svc
    workos -.->|"signed webhooks"| svc

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    classDef soft fill:#F4F1E6,stroke:#2D573A,color:#1F3D2B
    class app,sw,cdn,svc brand
    class pg,stripe,workos,resend soft
    style browser fill:none,stroke:#7A9482
    style hosting fill:none,stroke:#7A9482
    style providers fill:none,stroke:#7A9482
```

## Module boundaries

Core capabilities are always present. Business modules can be active, read-only or off for each business. Not every module supports read-only.

```mermaid
flowchart TB
    subgraph optional["Business modules, set per business"]
        direction TB
        res["Reservations"]
        coach["Coaching"]
        events["Events"]
        mem["Memberships<br/>and packages"]
        pos["Restaurant<br/>and POS"]
        sched["Employee<br/>scheduling"]
        pay["Payroll"]
        an["Analytics"]
        res ~~~ pos
        coach ~~~ sched
        events ~~~ pay
        mem ~~~ an
    end

    subgraph core["Platform core, always on"]
        direction TB
        id["Identity<br/>and access"]
        ten["Businesses<br/>and locations"]
        hours["Operating<br/>calendar"]
        price["Pricing<br/>and checkout"]
        money["Payments<br/>and refunds"]
        notif["Notifications"]
        id ~~~ price
        ten ~~~ money
        hours ~~~ notif
    end

    optional --> core

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    classDef soft fill:#F4F1E6,stroke:#2D573A,color:#1F3D2B
    class res,coach,events,mem,pos,sched,pay,an brand
    class id,ten,hours,price,money,notif soft
    style optional fill:none,stroke:#7A9482
    style core fill:none,stroke:#7A9482
```

Two rules make optional modules safe:

- **Obligations outlive the module.** Switching a module off does not block refunds, webhooks or bookings that already exist.
- **The record decides, not the current setting.** A reservation keeps the price and payment tracking it was given. Changing the settings later does not reprice existing bookings.

## Multi-tenant request path

```mermaid
flowchart TB
    req["Request"] --> auth["Authenticate<br/>session"]
    auth --> scope["Resolve business<br/>and location scope"]
    scope --> mod["Check module<br/>access"]
    mod --> role["Check role<br/>and ownership"]
    role --> data["Load records<br/>inside that scope"]
    data --> ok["Response with<br/>public identifiers only"]
    scope -. "outside scope" .-> nf["Not found"]
    data -. "other tenant or missing" .-> nf

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    classDef soft fill:#F4F1E6,stroke:#2D573A,color:#1F3D2B
    class req,auth,scope,mod,role,data brand
    class ok,nf soft
```

A business and its locations are public, because each has a booking site, so a request for the wrong one can be refused openly. Private records are the ones that answer "not found".

Details: [Tenant isolation](multi-tenancy.md).

## Reservation lifecycle

```mermaid
stateDiagram-v2
    [*] --> Held: customer picks a time
    Held --> Expired: hold runs out
    Held --> Booked: checkout completes
    [*] --> Booked: staff or recurring series
    Booked --> CheckedIn: customer arrives
    Booked --> Cancelled
    Booked --> NoShow
    CheckedIn --> Completed
    Expired --> [*]
    Cancelled --> [*]
    NoShow --> [*]
    Completed --> [*]
```

This is a simplified view. Whether a booking currently has a bay is tracked separately from its status: maintenance can take the bay away without cancelling the booking.

Details: [Preventing double bookings](reservation-concurrency.md).

## Payment lifecycle

```mermaid
stateDiagram-v2
    [*] --> Prepared: price and terms frozen
    Prepared --> AwaitingPayment: payment session opened
    AwaitingPayment --> Closed: abandoned or expired
    AwaitingPayment --> Paid: confirmed with provider
    Paid --> Fulfilled: booking and benefits commit together
    Paid --> Recovering: cannot fulfil right now
    Recovering --> Fulfilled: retry succeeds
    Recovering --> Refunded: fulfilment is impossible
    Recovering --> NeedsReview: outcome cannot be proven
    NeedsReview --> Refunded: resolved
    Fulfilled --> Refunded: staff refund
    Fulfilled --> [*]
    Closed --> [*]
    Refunded --> [*]
```

Each arrow is a separate step with its own saved state. A declined card leaves the payment open, so the customer can try another one.

Details: [Coordinating payments and bookings](payment-architecture.md).

## Delivery and testing

```mermaid
flowchart TB
    subgraph verify["Automated verification"]
        direction LR
        dev["Feature branch"] --> fast["Fast backend and<br/>frontend suites"]
        fast --> pgt["Real PostgreSQL<br/>and race tests"]
        pgt --> rc["Packaged<br/>application"]
        rc --> drill["Old and new version<br/>on one database"]
    end
    subgraph release["Release"]
        direction LR
        stage["Manual<br/>checklist"] --> pre["Read-only<br/>production checks"]
        pre --> prod["Production<br/>overlapping deploy"]
        prod --> post["Post-deploy<br/>verification"]
    end
    verify --> release

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    classDef soft fill:#F4F1E6,stroke:#2D573A,color:#1F3D2B
    class dev,fast,pgt,rc,drill soft
    class stage,pre,prod,post brand
    style verify fill:none,stroke:#7A9482
    style release fill:none,stroke:#7A9482
```

This is the full sequence. The two-version drill is used for larger schema changes, not for every release.

Details: [Testing and reliability](testing-and-reliability.md) and [Safe schema evolution](safe-deployments.md).

## Decisions and tradeoffs

| Decision | Reason | Cost I accepted |
|---|---|---|
| Modular monolith | Booking, pricing and benefit records commit in one database transaction | Boundaries need automated guards, and all modules share the same capacity |
| Pessimistic locks for bookings | Conflicts are expected at busy times, and a clear winner is better than a retry storm | Bookings of the same bay wait for each other, and lock order must be designed and tested |
| Saved payment state with a recovery job | Stripe cannot join a database transaction | A paid booking can be pending for a short time, and more states need testing |
| PostgreSQL for job queues | A job commits with the data it belongs to, with no broker to operate | Lower throughput ceiling than a dedicated broker |
| Third-party identity, own sessions | Passwords stay with a specialist while roles and revocation stay with the product | Two systems to keep in step |
| Read-only offline schedule | Staff can see the day, with no conflicting bookings to merge later | Changes wait until the connection returns |
