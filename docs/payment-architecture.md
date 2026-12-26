# Coordinating payments and bookings

[Back to README](../README.md)

## The problem

A card payment lives at Stripe and a booking lives in PostgreSQL, and no transaction covers both. Between them, a browser closes, a webhook arrives twice or not at all, a hold expires, or the server restarts after the card was charged.

There are two bad outcomes: a customer who paid and has no booking, and a customer who is charged or refunded twice. Each venue is also paid on its own connected account, so money must never move through the wrong one.

## Why simple approaches fail

- **Trusting the success page.** The customer may never return to it.
- **Trusting the webhook alone.** It can be late, duplicated or out of order.
- **Calling the provider inside a database transaction.** A slow provider then holds locks and connections, and a rollback cannot undo a charge.
- **Retrying on a timeout.** A timeout does not mean failure. The charge or refund may have gone through.

## Alternatives considered

| Option | Tradeoff |
|---|---|
| Book first, charge later | Simple, but the venue carries unpaid bookings |
| Charge first, then look for a bay | Refunds become routine |
| Workflow engine or message broker | Powerful, but another critical system to run, and a payment here has few steps |
| **State machine in PostgreSQL, with a recovery sweep** | Chosen: state commits with the business data, and one mechanism covers crashes, lost webhooks and lost responses. The cost is more states to design and test |

## The design

```mermaid
sequenceDiagram
    participant C as Customer
    participant Y as YoyaFlow
    participant P as Payment provider
    C->>Y: confirm checkout
    Y->>Y: freeze price, benefits and terms
    Y->>P: open payment session (idempotent)
    C->>P: pay
    par whichever arrives first
        P-->>Y: signed webhook
    and
        C->>Y: return to site
    end
    Y->>P: read the actual payment state
    Y->>Y: record the payment (transaction 1)
    Y->>Y: fulfil the order (transaction 2)
    Note over Y,P: A scheduled sweep picks up anything left unfinished
```

1. **Freeze the deal.** The server saves a plan with price, discounts, credits and currency that does not change afterwards. That plan is what gets charged and fulfilled.
2. **Keep provider calls outside transactions.** The intent is committed before the call and the result is recorded after it. Calls that create a payment or refund carry an idempotency key, so Stripe treats a repeat as the same request while it remembers the key.
3. **Treat webhooks as hints.** A verified event triggers a fresh read from the provider. The event's own contents never mark something as paid.
4. **Record the money first, then fulfil.** The captured payment is committed on its own. Booking, purchases and benefits then commit together in a second transaction. If that one fails, the record of the payment is still there to recover from.
5. **Let every path meet at one step.** Webhook, browser return and sweep all lead to the same fulfilment command. It locks the payment's row and checks its state, so a repeat finds the work done and changes nothing.
6. **Classify failures.** Temporary failures are retried for a limited time. If fulfilment is impossible, for example because the bay is gone, the payment is refunded.
7. **Look before repeating a refund.** After an unknown outcome, the system searches the provider for an existing refund before it submits another.
8. **Pin the account.** Each payment records the connected account it used, and its refunds always go back through that account.

## Which mechanism does what

| Concern | Mechanism |
|---|---|
| The same webhook delivered twice | Each event is recorded under a unique key. A processed event is acknowledged and not run again |
| The same request sent to Stripe twice | Stripe's idempotency keys |
| Two paths fulfilling one payment | Row locks and a state check in PostgreSQL |
| Work interrupted halfway | The sweep, which may run a step more than once |

This is not exactly-once processing across two systems. Messages and jobs can repeat. The design makes sure that repeating them has **at most one effect** on the booking and the ledger.

## What the design enforces

- One payment is fulfilled at most once, however many events arrive.
- An amount or currency sent by the browser has no effect on what is charged.
- Refunds, including several partial ones, are checked against the amount captured before they are sent. Stripe enforces the same limit.
- When an outcome cannot be proven, it is flagged for a person instead of guessed.

## How it was tested

- PostgreSQL race tests for duplicate confirmations, refunds racing fulfilment, and expiry racing payment.
- A disposable local environment connected to the **real Stripe sandbox**, driven through a real browser. It covered declines, 3-D Secure, closed tabs, lost connections, duplicate and reordered webhooks, provider outages and server restarts.
- Results were compared across four sources: the customer's screen, the staff screen, Stripe's own records and the database.

## Outcome

On 24 December 2026, all 130 checks in the purchase-journey suite passed against Stripe's sandbox. The suite covers bookings, league bookings, lessons, packages, memberships and paid events. For monthly memberships it stops at Stripe's hosted page, whose card entry could not be automated, so that step was tested separately. When two customers paid for the same lapsed slot, one booking was made and the other customer was refunded automatically.

Testing also exposed defects that service-level tests had missed, including a refund that could be recorded twice under concurrent replay. They were fixed and retested.

## Limits

- These are sandbox results. No live customer card payment has gone through this flow yet.
- A paid booking can be pending for a short time while recovery runs.
- Refunds with an unknown outcome may need a person to check them in Stripe.
