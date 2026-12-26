# Tenant isolation

[Back to README](../README.md)

## The problem

Every business on YoyaFlow shares one application and one database. A mistake in one query could show a venue its competitor's customers.

People complicate it. A customer may book at two venues. A coach may teach at several locations. An administrator may manage one location or all of them. "Which tenant is this user?" does not have a single answer.

## Why simple approaches fail

- **Trusting the identifier in the URL.** Changing it is the first thing an attacker tries.
- **Relying on unguessable identifiers.** A random ID leaks through links, emails and screenshots. It names a record; it does not grant access to it.
- **Answering "forbidden".** That confirms the record exists.
- **Relying on code review.** Across hundreds of endpoints, one will eventually be missed.

## Alternatives considered

| Option | Tradeoff |
|---|---|
| Database per tenant | Strongest separation, but every migration multiplies and shared customer accounts become difficult |
| Schema per tenant | Similar costs, with awkward connection pooling |
| Row-level security as the main control | Useful as a second layer, but role, location and ownership rules are richer than a row filter |
| **Shared schema with scope enforced in the application** | Chosen: simple to operate, provided enforcement is systematic and tested |

## The design

1. **Scope comes from the signed-in user.** The business and location in a request are checked against what that user may reach. They are never taken as proof of access.
2. **Lookups carry their scope.** Records are loaded by identifier and tenant together, so a record from another tenant is simply not found.
3. **Missing and foreign look the same.** For private records, both return the same "not found" response. Businesses and locations are public, so those can be refused openly.
4. **Two identities per record.** Internal numeric keys stay inside the backend. Everything outside sees a random public identifier, translated once at the boundary. It only names the record. Every request still goes through the access checks, even with a valid identifier.
5. **Access has separate layers.** Module access, role and ownership are independent checks, and all must pass. Whether a business has a module is not revealed to outsiders.
6. **Accounts are linked by verified identity.** A matching email address alone never joins two accounts.
7. **Locks and background work are scoped.** Checkout locks are held per business and booking locks per bay or location, so one venue's checkout does not lock another's. Scheduled clean-up handles each business separately, so a failure in one does not undo the others.

## What is shared

This is isolation of data and access, not of performance. All businesses use the same application instances, connection pool and database. Load tests showed that a few slow requests can delay everyone on an instance. Timeouts, rate limits and short transactions limit the effect, but a very busy tenant can still slow the others down. Separate capacity per tenant would be a different design.

## What is enforced

- Requests for private records outside the user's scope are refused, with the same answer as for a record that does not exist.
- API responses use public identifiers. Any exception must be listed and reviewed, or a test fails.
- A business with missing module configuration gets less access, not more.

## Keeping it true as the code grows

The main safeguard is automated. Architecture tests discover endpoints and data contracts by scanning the code, and fail when:

- a response type exposes an internal identifier;
- a new endpoint of an optional module has no access rule;
- an exception list grows without review. Those lists are designed only to shrink.

Other tests inspect real JSON responses for numeric identifiers, and act as one tenant against another's records.

These controls reduce the chance of a mistake and catch many of them early. They are not proof that no vulnerability exists.

## Outcome

The platform began with numeric identifiers. I moved every externally visible record to public identifiers in stages, one family at a time, while leaving internal keys and financial history unchanged. The guards written for that migration now check every new feature.

In the pre-launch concurrency campaign, simultaneous load on two businesses produced no cross-tenant rows.
