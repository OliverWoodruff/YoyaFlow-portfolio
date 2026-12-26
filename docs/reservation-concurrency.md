# Preventing double bookings

[Back to README](../README.md)

## The problem

A bay can hold one booking at a time. Bookings arrive from the public site, the front desk, the coach portal, recurring series and events, often for the same popular hour. Bays also go out of service, coaches change their hours and holds expire in the middle of a payment.

One double booking means two groups at the counter and one bay. Staff stop trusting the calendar.

## Why simple approaches fail

**Check, then insert.** Two requests both see a free bay, and both insert. An early version of the staff route had a variant of this bug: a competing booking that committed between the check and the insert went unseen. I reproduced it on PostgreSQL before redesigning the protocol.

**Lock the bookings you find.** An empty slot has no row to lock.

**Test on an in-memory database.** Its locking behaviour differs from PostgreSQL's, so races pass there that fail in production.

## Alternatives considered

| Option | Why not, or not alone |
|---|---|
| Serializable isolation | Conflicts surface as aborted transactions, and every caller needs a safe retry |
| Database exclusion constraint | Strong for one bay and one time range, and it would hold even if the application had a bug. The rules also involve expiring holds, buffers, events, maintenance and coaches, so it could only be a second layer |
| Optimistic versioning | Good for two people editing one booking, but it cannot see a booking that does not exist yet |
| One lock per location | Correct and simple. It was the first version, but it made unrelated bays wait for each other |

## The design

Lock the resources, not the bookings.

```mermaid
sequenceDiagram
    participant A as Request A
    participant DB as PostgreSQL
    participant B as Request B
    A->>DB: lock bay 3
    B->>DB: lock bay 3
    Note over B,DB: B waits
    A->>DB: check availability, insert, commit
    DB-->>A: booked
    DB-->>B: lock granted
    B->>DB: check availability again
    DB-->>B: bay 3 is taken
    Note over B: another bay, or a clear refusal
```

1. **One protocol for every writer.** All routes that create or move a booking go through the same component, which locks bays and then coaches, each in ascending order. Operations that follow the same order do not wait for each other in a circle, which removes the usual cause of deadlocks between bookings. It does not rule out every deadlock: code outside the protocol, or a lock taken by a foreign key, can still cause one. PostgreSQL then cancels one transaction, and the user can safely try again.
2. **Read after locking.** Availability is always read after the locks are held, and they are held until commit.
3. **Lock only what is needed.** A staff booking of a chosen bay locks that bay. A request for "any bay" of a type locks the bays of that type. The whole location is locked when any bay will do, which includes most public bookings, and when the bays themselves change, as in maintenance.
4. **Assignment happens under the lock.** Automatic assignment picks from bays it already holds, so no other booking can take its choice first.
5. **Time decides, not status.** A bay in maintenance until noon can be booked from noon.
6. **Holds expire by the clock.** An expired hold stops blocking immediately, even if cleanup has not run.

Edits to an existing booking add version checks on top, so a save from a stale browser tab is refused instead of overwriting a colleague's change.

## What the protocol enforces

- Two active bookings cannot be committed on the same bay at overlapping times, as long as every writer uses the protocol. Tests check that the booking paths do.
- Overlapping lessons for a coach are refused on every booking route, including across locations.
- When staff or a coach repeat a request with the same key, they get the original booking back.
- A late payment for a hold that has lapsed is checked again. If the bay is gone, the booking is not made and the payment is refunded.

The rule lives in the application, not in a database constraint. A direct change to the database could break it, so a scheduled check looks for overlapping bookings.

## How it was tested

- **Deterministic race tests** on real PostgreSQL. One transaction is paused at a precise point while another runs, so each interleaving is exercised on purpose rather than by luck.
- **A concurrency rig** that sends real HTTP requests to the packaged application, then judges each scenario from the rows in the database rather than from the responses.
- **Fault injection**: database connections killed mid-booking, and responses lost after commit.
- **Architecture tests** that fail if a known booking path stops using the lock protocol.

## Outcome

The campaign ran in November 2026, before launch, on one application instance with a disposable PostgreSQL 17 database. Race scenarios used up to 100 simultaneous requests, and load runs brought the total to about 30,000 reservations. No scenario double-booked a bay, created a duplicate from a retry, or wrote a row across businesses.

It also found real problems. A coach could be deactivated while a lesson for them was being committed. Staff could book one coach twice, because that route had no rule against it. Unrelated bookings competed for a shared lock and were turned away as busy. All three were fixed and now have regression tests.

### Throughput

Moving from location locks to bay locks raised staff booking throughput at one location more than threefold. The conditions matter: five concurrent clients booking different, chosen bays at an eight-bay location, with about 20 ms of added latency for each database round trip. One client alone was no faster, and bookings of the same bay still wait for each other. After the change the limit was the number of request threads, not the lock. This is a comparison on a test rig, not a figure for production.
