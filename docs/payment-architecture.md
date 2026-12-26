# Payments that converge

[Back to README](../README.md)

## The problem

A card payment and a booking live in two systems with no shared transaction. Between them, a browser closes, a webhook arrives twice or not at all, a hold expires, or the server restarts after the card was charged.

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
| **State machine in PostgreSQL, with a recovery sweep** | Chosen: state commits with the business data, and one mechanism covers crashes, lost webhooks and lost responses |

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
    Y->>Y: fulfil once, in one transaction
    Note over Y,P: A scheduled sweep picks up anything left unfinished
```

1. **Freeze the deal.** The server records an immutable plan with price, discounts, credits and currency. That plan is what gets charged and fulfilled.
2. **Keep provider calls outside transactions.** Intent is committed before the call and the result is recorded after it.
3. **Treat webhooks as hints.** A verified event triggers a fresh read from the provider. The event's own contents never mark something as paid.
4. **Let every path meet at one step.** Webhook, browser return and sweep all lead to the same fulfilment command, which locks the attempt and runs once.
5. **Classify failures.** Temporary failures are retried. If fulfilment is impossible, for example because the bay is gone, the payment is refunded.
6. **Look before repeating a refund.** After an unknown outcome, the system searches the provider for an existing refund before it submits another.
7. **Pin the account.** Each payment records the connected account it used, and its refunds always go back through that account.

## Guarantees

- Fulfilment happens at most once per payment, however many events arrive.
- An amount or currency sent by the browser has no effect on what is charged.
- Refunds, including several partial ones, cannot exceed the amount captured.
- When an outcome cannot be proven, it is flagged for a person instead of guessed.

## How it was tested

- PostgreSQL race tests for duplicate confirmations, refunds racing fulfilment, and expiry racing payment.
- A disposable environment connected to the **real Stripe sandbox**, driven through a real browser. It covered declines, 3-D Secure, closed tabs, lost connections, duplicate and reordered webhooks, provider outages and server restarts.
- Each check compared four sources: the customer's screen, the staff screen, Stripe's own records and the database.

## Outcome

In full sandbox testing in December 2026, all 130 checks in the purchase-journey suite passed. When two customers paid for the same lapsed slot, one booking was made and the other customer was refunded automatically.

Testing also exposed defects that service-level tests had missed, including a refund that could be recorded twice under concurrent replay. They were fixed and retested.
