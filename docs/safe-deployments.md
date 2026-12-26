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
| **Forward-only changes with overlapping versions** | Chosen: one database and little or no interruption, but more discipline for each change |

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
2. **Expand, then contract, when compatibility needs it.** New structures arrive first. Old ones are removed only when no running version needs them.
3. **Readers before writers.** A new status value ships first in code that can read it, and only later in code that writes it.
4. **Bounded waiting.** Lock and statement time limits apply to migrations. A change that cannot get its lock fails, the new version does not become healthy, and the old one keeps serving.
5. **Release switches.** Risky behaviour is deployed switched off, then enabled once the old version is gone.
6. **Data checks before and after.** Read-only queries confirm that real data meets a migration's assumptions, and later that the result is healthy.

## What is and is not promised

**Mixed versions.** Each release is designed so that the version just before it can run on the new schema. Older versions are not covered. Some new features must wait until the old version is gone, and the runbook for that release lists them.

**Downtime.** The aim is to avoid it. The new version starts beside the old one and takes over once it is healthy. That lowers the risk of an interruption but does not guarantee there is none, because a migration can still hold a lock for a short time.

**Rollback.** Rolling back means running the previous code again. The schema and the data stay as they are.

| Situation | Is a code rollback safe? |
|---|---|
| Only new tables or optional columns were added | Yes, for the previous version |
| New background jobs are waiting | After they have finished, because the old version may not know them |
| Data exists in a form the old version cannot read | No, or only with written limits. The fix goes forward |
| An old structure has been removed | No, for any version that still used it |

The application also refuses to start with certain unsafe settings. For example, a test copy cannot be configured to email real customers.

## How it was tested

- **Upgrade tests** that build a populated database at the previous version, migrate it, and check that no existing value changed.
- **A two-version drill** with the real packaged applications. The old version serves continuous traffic while the new one starts and migrates. Both then serve together, the new one stops, and the old one restarts alone on the new schema. It runs on a local machine with a small, populated test database.

## Outcome

The drill for the release candidate of December 2026 passed all 18 checks on 23 December and again on 25 December, the second time with production's memory limit. On 23 December the old version answered all 474 requests successfully while the new one applied 34 migrations.

An earlier drill found a problem, before release, that simpler tests had missed. Adding a column broke the old version's cached queries, but only if it had been serving traffic before the migration. Since then the drill always starts with the old version under load.

On 25 December 2026 production had applied 239 migrations, with no failed migration in its history. The drill shows compatibility for the traffic it sends. It does not reproduce production's data size or load.
