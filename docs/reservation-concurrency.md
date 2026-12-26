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
| Database exclusion constraint | Strong for one bay and one time range. The rules also involve expiring holds, buffers, events, maintenance and coaches |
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

1. **One protocol for every writer.** All routes that create or move a booking go through the same component, which locks bays and coaches in one fixed order. A fixed order prevents deadlocks between bookings.
2. **Read after locking.** Availability is always read after the locks are held, and they are held until commit.
3. **Lock only what is needed.** A booking locks the bays it will use. Operations that change the bays themselves, such as maintenance, lock the whole location.
4. **Assignment happens under the lock.** Automatic assignment picks from bays it already holds, so its choice cannot go stale.
5. **Time decides, not status.** A bay in maintenance until noon can be booked from noon.
6. **Holds expire by the clock.** An expired hold stops blocking immediately, even if cleanup has not run.

Edits to an existing booking add version checks on top, so a stale browser tab cannot overwrite a colleague's change.

## Guarantees

- Two active bookings cannot be committed on the same bay at overlapping times through any application route.
- A coach cannot be committed twice at the same time, including across locations.
- A retried request with the same key returns the original booking.
- A late payment for a hold that has lapsed is checked again. If the bay is gone, the booking is not made.

## How it was tested

- **Deterministic race tests** on real PostgreSQL. One transaction is paused at a precise point while another runs, so each interleaving is exercised on purpose rather than by luck.
- **A concurrency rig** that sends real HTTP requests to the packaged application, then judges each scenario from the rows in the database rather than from the responses.
- **Fault injection**: database connections killed mid-booking, and responses lost after commit.
- **Architecture tests** that fail if a booking route stops using the lock protocol.

## Outcome

The pre-launch campaign ran up to 100 simultaneous requests per scenario and created about 30,000 reservations. No scenario produced a double booking, a duplicate from a retry, or a cross-tenant row.

It also found real problems. A coach could be deactivated while a lesson for them was being committed, and unrelated bookings competed for a shared lock. Both were fixed and now have regression tests. Moving from location locks to bay locks raised booking throughput at one location more than threefold in a test rig that simulates hosted database latency.
