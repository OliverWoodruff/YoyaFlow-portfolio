# Recurring reservations

[Back to README](../README.md)

## The problem

"Every Tuesday at 7, until June." It sounds like a loop around the booking function, but some of those Tuesdays are taken, one is a holiday and one has a bay in maintenance. Each date must respect the same locks and rules as a single booking.

Later, staff want to move all future dates by an hour, change the coach, or cancel from March onward, while other people keep editing individual dates.

## Why simple approaches fail

- **One request, one transaction.** It holds locks on months of bookings, blocks other customers and times out. One conflict undoes everything.
- **A loop without a record.** If the server restarts at date 40, nobody knows which dates exist, and running it again creates duplicates.
- **Skipping failures silently.** The customer arrives on a date that was never booked.
- **Treating every error alike.** "This bay is taken" is final. "The database was busy" is not.

## Alternatives considered

| Option | Tradeoff |
|---|---|
| Store a rule and compute the dates | Compact, but every availability check must expand every rule, and per-date changes need exceptions |
| External queue | Another system to operate, and the job and its data can disagree |
| **Real reservations, created by a durable job in PostgreSQL** | Chosen: each date is an ordinary booking, and progress is part of the same database |

## The design

```mermaid
flowchart LR
    sub["Staff submit series"] --> rec["Job and one row<br/>per date saved"]
    rec --> ack["Immediate reply"]
    rec --> work["Worker claims job<br/>for a limited time"]
    work --> one["One date,<br/>one transaction"]
    one --> made["Booked"]
    one --> conf["Conflict:<br/>reason recorded"]
    one --> retry["Temporary failure:<br/>retry later"]
    retry --> one
    conf --> staff["Staff resolve<br/>the date"]

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    classDef soft fill:#F4F1E6,stroke:#2D573A,color:#1F3D2B
    class sub,rec,work,one brand
    class ack,made,conf,retry,staff soft
```

1. **Accept quickly, work in the background.** The request saves the job and every planned date, then returns. Staff watch progress and keep working.
2. **One date, one transaction.** The booking and the record that it was made commit together, so neither can exist without the other.
3. **Leases, not permanent ownership.** A worker owns a job for a limited time and renews it as it goes. If it dies, another worker continues from the last committed date.
4. **Permissions are checked again for each date.** If access is revoked halfway, the rest stops.
5. **Final and temporary failures are separated.** Conflicts are shown to staff with a reason. Temporary failures are retried with increasing delays.
6. **Fairness.** Long series are processed in batches so that a short one is not stuck behind them.
7. **The same pattern for changes.** "Change all future dates" and "cancel from here" are also jobs. A date someone else has edited in the meantime is reported, not overwritten.

## Guarantees

- Each date is booked at most once, whatever crashes or is submitted twice.
- Every requested date ends in a visible outcome.
- A conflict on one date does not affect the others.
- Two operations on the same series cannot run at the same time.

## How it was tested

- The same series submitted ten times at once: one job, each date booked once.
- Two overlapping series competing for one bay: one winner per date.
- Single bookings racing a running series.
- The application killed in the middle of a series, then restarted.
- An upgrade test that keeps the previous version's jobs working after the schema changes.

## Outcome

In the crash test, the process was killed after 16 of 120 dates. After the restart, the job finished with exactly 120 reservations and no duplicates.
