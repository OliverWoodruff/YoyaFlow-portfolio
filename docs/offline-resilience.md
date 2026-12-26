# Offline emergency access

[Back to README](../README.md)

## The problem

When a venue loses its connection, customers still arrive. Staff need to know who is booked, on which bay, and which coach is teaching.

The schedule must therefore already be on a device at the venue, which creates a second problem. Front-desk computers are shared, sometimes nobody is signed in, and a lost laptop should not hand over customer information.

## Why simple approaches fail

- **Caching API responses.** Personal data ends up unencrypted in the browser with no clear expiry, and an old schedule can look current.
- **Requiring a signed-in administrator to refresh the copy.** On the day it matters, the copy is from last week.
- **Offline editing.** Two people sell the same bay, and someone has to merge the result.
- **Trusting the browser's "online" flag.** It reports on the network adapter, not on whether the service can be reached.

## Alternatives considered

| Option | Tradeoff |
|---|---|
| Printed daily schedule | Reliable, and out of date after the first change |
| Full offline sync with writes | Most capable, but it weakens the guarantee that a bay is sold once |
| **Encrypted read-only snapshot on enrolled devices** | Chosen: covers the urgent need without weakening bookings |

## The design

```mermaid
flowchart LR
    admin["Administrator<br/>enrols device"] --> keys["Device creates keys;<br/>private keys stay local"]
    keys --> sync["Device proves identity<br/>and refreshes snapshot"]
    sync --> store["Encrypted copy<br/>with expiry"]
    store --> outage{"Service<br/>reachable?"}
    outage -->|yes| live["Live application"]
    outage -->|no| view["PIN unlocks<br/>read-only schedule"]

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    classDef soft fill:#F4F1E6,stroke:#2D573A,color:#1F3D2B
    class admin,keys,sync,store brand
    class outage,live,view soft
```

1. **The device has its own identity.** An enrolled device proves possession of a private key to refresh its snapshot. It has no user session and can reach nothing else.
2. **The snapshot is encrypted for that device** and carries an expiry that cannot be extended by editing local data.
3. **Less data.** It holds what the front desk needs for the day. Payments, payroll, notes and contact details are left out.
4. **Read-only by construction.** The offline screens do not import the code that talks to the API, and a test enforces that.
5. **Reachability is measured.** The application asks the service directly and treats browser events as hints.
6. **Nothing is replayed.** A booking or payment that fails offline fails visibly. It is not queued and sent later without the user knowing.

Employees, coaches and customers have a similar personal view of their own schedule.

## Guarantees and limits

- A copied device identifier is useless without the private key.
- Removing a device stops new snapshots at once.
- A device that is already offline keeps its last copy until the copy expires. No design can reach a disconnected computer, so the lifetime is short and the content small.

## How it was tested

- Cryptography is checked **across languages**: the Java server verifies browser-produced signatures, and the browser opens server-sealed data, with neither side mocked.
- Concurrency tests cover enrolment limits and one-time proofs.
- Browser tests run the production build offline, through reload, recovery and sign-out.
