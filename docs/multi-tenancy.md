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
| Row-level security as the main control | Valuable as a second layer, but role, location and ownership rules are richer than a row filter |
| **Shared schema with scope enforced in the application** | Chosen: simple to operate, provided enforcement is systematic and tested |

## The design

1. **Scope comes from the session.** The business and location in a request are checked against what the signed-in user may reach. They are never taken as proof.
2. **Lookups carry their scope.** Records are loaded by identifier and tenant together, so a record from another tenant is simply not found.
3. **Missing and foreign look the same.** Both return the same "not found" response.
4. **Two identities per record.** Internal numeric keys stay inside the backend. Everything outside sees a random public identifier, translated once at the boundary.
5. **Access has separate layers.** Module access, role and ownership are independent checks, and all must pass. Whether a business has a module is not revealed to outsiders.
6. **Accounts are linked by verified identity.** A matching email address alone never joins two accounts.
7. **Background work is scoped too.** One busy business delays its own checkouts, not everyone's.

## Guarantees

- A user cannot read or change a record outside their scope, or learn from the response that it exists.
- Internal identifiers do not appear in API responses.
- A business with missing module configuration gets less access, not more.

## Keeping it true as the code grows

The main safeguard is automated. Architecture tests discover endpoints and data contracts by scanning the code, and fail when:

- a response type exposes an internal identifier;
- a new endpoint has no module classification;
- an exception list grows without review. Those lists are designed only to shrink.

A second layer inspects real JSON responses at runtime for numeric identifiers. Integration tests act as one tenant against another's records.

## Outcome

The platform began with numeric identifiers. I moved every externally visible record to public identifiers in stages, one family at a time, while leaving internal keys and financial history unchanged. The guards written for that migration now protect every new feature.

In the pre-launch concurrency campaign, simultaneous load on two businesses produced no cross-tenant rows.
