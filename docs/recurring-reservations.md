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
2. **One date, one transaction.** The worker locks the date's row and continues only if it is still waiting. The booking and the record that it was made then commit together.
3. **Leases, not permanent ownership.** A worker owns a job for a limited time and renews it as it goes. If it dies, the lease runs out and a worker continues with the dates that are left. The lease avoids wasted work. The locked row is what prevents a duplicate.
4. **Permissions are checked again for each date.** If access is revoked halfway, the rest stops.
5. **Final and temporary failures are separated.** Conflicts are shown to staff with a reason. Temporary failures are retried with increasing delays, up to a limit, and then listed for staff.
6. **Short batches.** Work is done in batches, with no connection or lock held in between. Creating, changing and cancelling series take turns. Jobs of the same kind run oldest first, so a long series can delay a later one.
7. **The same pattern for changes.** "Change all future dates" and "cancel from here" are also jobs. A date someone else has edited in the meantime is reported, not overwritten.

## What the design enforces

- Each date is booked at most once per job, even if a worker crashes or the same request is sent again. An attempt can run more than once, but only one can commit.
- Each date ends as booked, in conflict or failed, and staff can see which.
- A conflict on one date does not affect the others.
- Only one background operation can run on a series at a time. Staff can still edit single dates.

## How it was tested

- The same series submitted ten times at once: one job, each date booked once.
- Two overlapping series competing for one bay: one winner per date.
- Single bookings racing a running series.
- The application killed in the middle of a series, then restarted.
- An upgrade test that keeps the previous version's jobs working after the schema changes.

## Outcome

In the crash test in November 2026, the process was killed after 16 of 120 dates. After the restart and once the lease had run out, the job finished with exactly 120 reservations and no duplicates. The test used one application instance and a disposable database.
