# Platform capabilities

[Back to README](../README.md) · [Product gallery](gallery.md)

YoyaFlow is modular. Each business turns on the modules it needs, and they all share one calendar, one customer record and one set of prices.

This page describes what is built. Which parts are switched on depends on the venue. Online checkout, refunds and payment recovery have been tested in Stripe's sandbox and have not yet handled live customer payments.

## Reservations and calendar

The front desk's main screen, and the core of the product.

- Day calendar by bay and by coach, with drag-and-drop to change time or bay.
- Automatic assignment of bays by number and type, for one booking or for everything that is waiting.
- A holding area for bookings that have lost their bay, with an issues panel that shows staff what still needs attention.
- Maintenance windows on a bay. Affected bookings are previewed first, then moved or held.
- Recurring series: create, extend, change all future dates, or cancel from a date onward. Dates that conflict are listed with a reason and can be resolved one at a time.
- Walk-ins without an account. Their history is linked later, only after they verify the same email address.
- Conflict detection when two people edit the same booking.
- Operating hours that run past midnight, and hours changes that take effect on a future date without altering past days.

## Public booking and checkout

- A booking site for each venue, with live availability by date, duration and bay type.
- Guest and account checkout, and short-lived holds while the customer decides.
- Pay at the venue, or by card through Stripe where the venue enables it.
- Online booking can be paused per location.
- Price, tax and benefits are decided on the server. The browser shows a price but never sets one.

## Pricing, memberships and packages

- Peak, off-peak, special-day and lesson rates, by business and location.
- League rates based on player count, with optional extra time.
- One-time and recurring memberships with member prices.
- Prepaid session packages, with an append-only usage ledger and expiry.
- Discount codes with eligibility, location, date and usage limits.
- Benefits can be combined in one checkout. Their use is saved in the same transaction as the booking, so repeating a request does not spend them twice.

## Customers

A directory with booking, purchase and membership history, notes and contact details, scoped to each business. Customers see the same facts in their own portal.

Personal data can be anonymized on request, while bookings and the financial records a business must retain stay in place.

## Coaching

Private, semi-private and group lessons; weekly availability with exceptions; booking rules; contracts and earnings. Overlapping lessons and events for the same coach are refused, whichever screen the booking comes from.

## Employees and payroll

Weekly scheduling with copy-week, open-shift requests, shift edit requests, availability and time off; contracts and pay periods for employees and coaches; an employee portal with shifts and earnings.

Shift tips feed into payroll, and corrections to closed pay periods leave the original record intact. YoyaFlow calculates earnings; paying staff and filing payroll taxes happen outside it.

## Events

Event templates, single and recurring events, registration with capacity, time slots, and allocation of bays and coaches on the shared calendar.

Registrations can be paid online, with automatic refunds when an event is cancelled.

## Restaurant and point of sale

Table floor, orders, preparation stations, checks split by seat, evenly or by item, menus, taxes, discounts and cash settlement. A tab can be tied to a reservation.

## Payment operations

Connected payment accounts per business or location, signed webhooks and refunds.

Automatic recovery of paid orders that could not be fulfilled, two-way synchronization of refunds, dispute tracking with email alerts, and card guarantees with no-show and late-cancellation fees. Card guarantees are covered by automated tests and have not yet been run against Stripe.

## Analytics

Revenue by source, utilization, booked hours, average reservation value, new customers, and cancellation and no-show rates, by period and location.

## Platform

- **Business modules**: each business has its own set of modules. Switching one off hides it, or makes it read-only where history must stay reachable, without deleting data.
- **Multi-location**: settings, hours, prices, staff and reporting by location, with business-wide defaults.
- **Accounts and roles**: administrators, coaches, employees and customers, with invitations, Google sign-in and one sign-in across venues.
- **Notifications**: booking confirmations, change notices and series summaries, sent from a durable queue.
- **Offline emergency access**: a read-only copy of the day's schedule on enrolled devices. See the [case study](offline-resilience.md).
- **Languages**: the public site is in English, French and Japanese.
