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
    outage -->|no| view["PIN unlocks<br/>read-only schedule,<br/>if not expired"]

    classDef brand fill:#2D573A,stroke:#1F3D2B,color:#F4F1E6
    classDef soft fill:#F4F1E6,stroke:#2D573A,color:#1F3D2B
    class admin,keys,sync,store brand
    class outage,live,view soft
```

1. **The device has its own identity.** An enrolled device signs a one-time challenge with a private key to refresh its snapshot. The key is created in the browser as non-extractable, so scripts can use it but the browser will not export it. The device has no user session, and its key gives access to one location's snapshot and nothing else.
2. **The snapshot is encrypted for that device.** The server encrypts it with a new key each time, and only the device's own read key can open it. That read key is stored locally, encrypted with the PIN.
3. **It expires.** The venue copy is valid for one day. The expiry date is bound to the encryption, so editing it makes the copy unreadable instead of extending it. The date is compared with the device's own clock.
4. **Less data.** It holds what the front desk needs for the day. Payments, payroll, notes and contact details are left out.
5. **Read-only by construction.** The offline screens do not import the code that talks to the API, and a test enforces that.
6. **Reachability is measured.** The application asks the service directly and treats browser events as hints.
7. **Bookings and payments are never queued.** One that fails offline fails visibly and is not sent later without the user knowing. The one exception in the product is the point of sale, where item changes on an open, unpaid tab wait for the connection. Each carries its own ID, so it is applied once.

Employees, coaches and customers have a similar personal view of their own schedule. It has no PIN, lasts longer (three days for staff, two weeks for customers) and is deleted on sign-out.

## What it protects against, and what it does not

| Situation | Result |
|---|---|
| Someone copies a device's identifier | No access. The server asks for a signature by the private key |
| A device is removed by an administrator | It gets no new snapshots, and deletes its copy the next time it connects |
| Someone edits the stored expiry date | The copy no longer decrypts |
| A removed device stays offline | It keeps its last copy until that expires. The server cannot reach a disconnected computer |
| The device clock is set back | An expired copy that is still stored could be opened with the PIN. Offline, there is no trusted clock to compare with |
| Someone copies the browser's storage | The PIN is short, so it could be guessed offline. The limit on wrong attempts only applies inside the application |
| Malware, or someone using an unlocked device | Not protected. Whatever the screen can show, they can read |

The PIN discourages casual access. The stronger limits are that the copy holds little data, lasts a short time, cannot change anything and stops being refreshed once the device is removed.

## How it was tested

- Cryptography is checked **across languages**: the Java server verifies browser-produced signatures, and the browser opens server-sealed data, with neither side mocked.
- Concurrency tests cover enrolment limits and one-time proofs.
- Browser tests run the production build offline, through reload, recovery and sign-out.
