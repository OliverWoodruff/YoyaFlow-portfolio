# Safe schema evolution

[Back to README](../README.md)

## The problem

YoyaFlow changes often and is in use while it changes. During a deployment the old and new versions run side by side for a short time against the same database. If something goes wrong, the old version has to run again on the new schema.

So a migration must be correct for the new code and safe for the code it replaces.

## Why simple approaches fail

- **Testing migrations on an empty database.** Most failures come from existing data.
- **Assuming the switch is instant.** With overlap, the old version meets columns, values and jobs it has never seen.
- **"Down" migrations.** Reversing a schema after real writes tends to lose data.
- **Ignoring locks.** A harmless-looking change can block every booking while it waits.

## Alternatives considered

| Option | Tradeoff |
|---|---|
| Maintenance window | Simple, but the venue is open long hours |
| Blue-green with two databases | Clean rollback of code, hard reconciliation of data |
| **Forward-only changes with overlapping versions** | Chosen: one database, no downtime by design, more discipline for each change |

## The design

```mermaid
flowchart LR
    expand["1. Expand<br/>add new structure"] --> read["2. Deploy code that<br/>understands both"]
    read --> write["3. Start writing<br/>the new form"]
    write --> contract["4. Remove the old form<br/>in a later release"]

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    class expand,read,write,contract brand
```

1. **Applied migrations never change.** A mistake is corrected with a new migration.
2. **Expand, then contract.** New structures arrive first. Old ones are removed only when no running version needs them.
3. **Readers before writers.** A new status value ships first in code that can read it, and only later in code that writes it.
4. **Bounded waiting.** Lock and statement time limits apply to migrations, so a blocked change fails quickly instead of stalling the venue.
5. **Release switches.** Risky behaviour is deployed switched off, then enabled once the old version is gone.
6. **Data checks before and after.** Read-only queries confirm that real data meets a migration's assumptions, and later that the result is healthy.

## Guarantees

- The previous version can run on the new schema, within limits that are written down for each release.
- Rolling back means redeploying code. The schema and the data stay.
- The application refuses to start if its settings contradict its environment. For example, a test copy cannot be configured to email real customers.

## How it was tested

- **Upgrade tests** that build a populated database at the previous version, migrate it, and check that no existing value changed.
- **A two-version drill** with the real packaged applications. The old version serves continuous traffic while the new one starts and migrates. Both then serve together, the new one stops, and the old one restarts alone on the new schema.

## Outcome

The most recent drill passed all 18 checks, using production's memory limit. In the first full rehearsal, the old version answered all 474 requests successfully while the new one migrated the database.

Production is at migration 239, with no failed migration in its history.
