# Saren Mawar

A website, tenant payment page and owner's back office for an 18-room kost (boarding house) in Denpasar, Bali. It is built on one idea: what a tenant reads online is what they sign, and what they are billed is what the agreement says.

Status: in final preparation for launch at [sarenmawar.com](https://sarenmawar.com).

This repository presents the project. The source code is private.

![The house page, with the headline "A new house, two floors under a glass roof" above a photo of the upstairs hall](screenshots/house.webp)

| Location | How to rent |
|:--|:--|
| ![A map of Renon with the house and six nearby places, next to a list of distances](screenshots/location.webp) | ![The renting steps, starting with a message and a viewing before any payment](screenshots/renting.webp) |

## What it does

### For people looking for a room

- Every page in Indonesian and English: the house, the rooms, the costs, the location, the house rules and how to rent.
- A first-payment calculator. Pick a move-in date and see the first payment line by line, worked out by the same code that writes the real bill.
- One tap to WhatsApp with the message already filled in.
- Light pages for phones, with no cookies on public pages.

### For tenants

- One private link, with no account and no password to forget.
- The current bill line by line, with what is paid and what is still open.
- Payment by QRIS or bank transfer. "I have paid" is one tap, which tells the owner and opens WhatsApp for the proof.
- Receipts, paid bills and the deposit held, always on the same page.

### For the owner

- One screen for today, built for a phone: payments to confirm, bills to send, late payments, tenants moving out.
- Monthly bills prepared by the system. Bills, reminders and receipts go out as ready-made WhatsApp messages.
- Late fees, part months, second occupants and parking calculated from the agreement, not by hand.
- Move-out in order: notice, handover, deductions, refund, each step recorded.
- The rental agreement as a Word file, filled in and ready to print and sign.
- A monthly report with an export for bookkeeping.

| The tenant's bill | The owner's day |
|:--|:--|
| ![A tenant page on a phone with a move-in payment listed line by line and the total still to pay](screenshots/tenant.webp) | ![The owner's screen on a phone, in Indonesian, listing bills to send with a WhatsApp button for each](screenshots/today.webp) |

The names and rents in these two screenshots are made up. The owner's screens are in Indonesian, because that is the language the owner works in.

### Built, not switched on yet

Viewing and booking requests on the site itself. The owner approves first and offers a specific room, and only then can the visitor pay a booking fee, which becomes the deposit.

## What makes it different

- **The agreement is the single source.** Every deadline, fee and rule the agreement fixes is kept in one place, and the pages, the calculator and the bills all read from it.
- **The system proposes, the owner decides.** It calculates fines and deposit deductions. It never applies them by itself.
- **No payment gateway, no gateway fee.** Tenants pay straight to the owner's own account, and the owner confirms each payment against the bank record.
- **Little personal data, and less over time.** Identity numbers are used once to fill in the agreement and are never stored. A former tenant's personal details are erased after a set period.
- **Runs on ordinary shared hosting.** No separate services to rent or maintain.

## Want this for your kost?

This is a complete system for one house, not a product you sign up for. For another kost, the agreement, the amounts and rules, the rooms, the words and the photos are replaced with yours.

To ask about a setup for your own kost, or about building something similar, get in touch through [sarenmawar.com](https://sarenmawar.com) or open an issue here.

## How it was built

**The brief.** A family-run kost with a detailed written agreement, and an owner who runs it from a phone. The site had to answer the usual questions before people message, and the back office had to show who lives where, who has paid and what to send to whom.

| Decision | Reason |
|:--|:--|
| Server-rendered pages, no front-end framework | Fast on phones, and simple enough for shared hosting |
| A private signed link instead of tenant accounts | Nothing to register or reset, and the link can be replaced at any time |
| Transfers confirmed by the owner | No fee per payment, and no third party holding tenant data |
| Billing rules written separately, tests first | Money logic is checked without a database or a browser |
| Bill status worked out from dates when read | A missed nightly job can delay a new bill, but never shows a wrong status for an existing one |

Built with Laravel 13, PHP, Blade, Tailwind CSS v4 and MySQL. More than 300 automated tests cover the billing rules, payments, bookings and pages. Every release can be rolled back.

## Rights

Copyright 2026, the repository owner. All rights reserved. The text, screenshots and photos here may be viewed, but not reused without written permission.

Map data in the location screenshot: OpenStreetMap contributors, available under the [Open Database License](https://www.openstreetmap.org/copyright).
