# Functional requirements

> Converted from the [requirements spec](https://claude.ai/artifact/9euPWp11rzwDTWPoSTpP5h) (version of 9 December 2026). Requirement IDs and priorities are unchanged.

## Users and roles

Six roles use the platform, each with its own login and only the permissions it needs.

| Role | Who | What they can do |
| --- | --- | --- |
| Platform administrator | Our team | Create and configure events, ticket types, pricing, queue settings, payment accounts, users and roles for any client |
| Festival manager | Festival director, ticketing manager | View live sales and gate dashboards, download reports, manage comps and holds, approve refunds, invite festival staff |
| Festival viewer | Board, finance, sponsors | Read-only dashboards and reports; no patron personal data unless granted |
| Exchange and gate staff | Ticket exchange desk, gate security | Scan tickets, verify holders, issue and replace wristbands, scan wristbands at gates; no access to sales or reports |
| Bar and zone staff | Bar staff, 18+ zone security | Tap or view a wristband to confirm 18+ status and zone access; sees no name or contact details |
| Patron | Ticket buyers and holders | Buy, hold, transfer and resell tickets, verify identity, manage their account |

**Requirements**

- **ROL-01 (Must):** Role-based access control, with permissions set per role and per event.
- **ROL-02 (Must):** Multi-factor authentication for every staff and client login.
- **ROL-03 (Must):** Every action that changes an event, a price, a ticket or a payment is written to an audit log with who, what and when.
- **ROL-04 (Should):** Single sign-on for our own staff; email invite with expiry for festival staff.
- **ROL-05 (Must):** Staff devices at the gate log in with a short-lived event session, so a lost phone can be revoked centrally.
## Event setup (administrator)

An administrator can set up a whole festival, from dates and venues to the last ticket rule, without a developer. Changes are drafted, previewed and then published, so nothing reaches the public by accident.

- **ADM-01 (Must):** Create an event with name, dates, sessions (days and individual shows), venues and stages, capacity per venue, timezone, branding and terms and conditions.
- **ADM-02 (Must):** Set capacity at three levels: whole festival, per day, and per venue or show. A ticket sale reduces every level it touches, and sales stop at whichever limit is reached first.
- **ADM-03 (Must):** Draft, preview and publish workflow, with a scheduled on-sale date and time and a scheduled off-sale.
- **ADM-04 (Must):** Configure ticket types, price tiers, purchase rules and add-ons (see the next three sections).
- **ADM-05 (Must):** Configure the on-sale queue: start time, release rate, hold time, per-person limits.
- **ADM-06 (Must):** Issue complimentary tickets (artists, crew, media, sponsors) and hold back stock for allocations, without it showing as sold.
- **ADM-07 (Must):** Configure wristband types, colours, zones and which ticket types map to which wristband.
- **ADM-08 (Must):** Create promo and access codes: percentage or dollar discounts, single or multi-use, limited to ticket types, with start and end dates. Presale codes unlock tickets before general sale.
- **ADM-09 (Should):** Clone last year's event as a starting point.
- **ADM-10 (Should):** Configure the purchase questions asked per ticket (for example accessibility needs, emergency contact, postcode for the festival's reporting).
- **ADM-11 (Must):** Configure fees: booking fee per ticket or per order, who absorbs payment costs, and the refund and transfer fee rules.
- **ADM-12 (Must):** Patron lookup: search by name, email, phone, order or ticket ID; reissue, cancel, refund or move a ticket, with the action logged.
## Ticket types and categories

Every ticket is a combination of three things: **what it gets you into** (whole festival, one day, one show), **who it is for** (age group or concession), and **when it was bought** (its price tier). The admin builds the ticket list from these building blocks instead of typing each combination by hand.

| Dimension | Examples for Port Fairy |
| --- | --- |
| Access | 4-day pass; Friday, Saturday, Sunday or Monday day pass; Saturday night single-artist show; camping or parking add-on |
| Age group | Adult (18+); Youth 13 to 17; Child 12 and under (free, registered) |
| Concession and access | Companion Card carer (free); pensioner or student concession if the festival adds them |
| Price tier | Early bird, Tier 1, Tier 2, Final release, Gate |

- **TKT-01 (Must):** Ticket types are defined by access, age group and price tier, and each has its own price, capacity, sale window and description.
- **TKT-02 (Must):** Multi-day passes, single-day passes and single-show tickets can be sold for the same event. A single-show ticket grants entry only to its venue and time window.
- **TKT-03 (Must):** Age-group tickets require date of birth for every holder. The system checks it against the ticket's age band at purchase and again at wristband exchange.
- **TKT-04 (Must):** Dependency rules: for example, a Youth ticket can only be bought with, or by a holder of, an Adult ticket, and a Child ticket must be linked to an adult holder. This matches the festival's current rule.
- **TKT-05 (Must):** Free tickets (children, Companion Card carers) go through the same checkout and are named and counted, but take no payment. Companion Card numbers are captured and checked.
- **TKT-06 (Must):** Add-ons (camping, parking, merchandise, workshops) can be sold with a ticket or later, and can carry their own capacity.
- **TKT-07 (Should):** Upgrades: a day pass holder can upgrade to a 4-day pass by paying the difference at current prices.
- **TKT-08 (Must):** Ticket types can be hidden and unlocked by an access code (artist guest lists, locals' presale, volunteer tickets).
- **TKT-09 (Should):** Bundles: a single product that issues several tickets (for example a family pass of 2 adults and 2 youth), with all holders named.
- **TKT-10 (Could):** Reserved seating for seated shows, with a seat map. The core design must not rule it out.
## Pricing: early bird and rising tiers

Prices step up automatically as tickets sell or as dates pass, whichever comes first, using rules the festival agrees in advance. Each step is a fixed, published price, not a live algorithm, so buyers can trust what they see and the festival stays clear of consumer-law risk.

Example: a 4-day adult pass might run Early bird $300 for the first 1,000 tickets or until 30 September, then Tier 1 $340 for the next 2,000, then Tier 2 $380 until sold out. The figures are illustrative only.

- **PRC-01 (Must):** Each ticket type has an ordered list of price tiers. A tier closes when its quantity sells out, its end date passes, or an admin closes it, and the next tier opens automatically.
- **PRC-02 (Must):** Tier quantities count tickets that are paid **or** held in an active checkout, so two buyers can never both get the last early bird ticket.
- **PRC-03 (Must):** A buyer always pays the price shown when their tickets were held, even if the tier changes while they are paying.
- **PRC-04 (Must):** Displayed prices include all mandatory fees (booking and service fees) next to the base price. This is required by the Unfair Trading Practices Act 2026 drip-pricing rules from 1 July 2027 ([Clayton Utz](https://www.claytonutz.com/insights/2026/october/dark-patterns-drip-pricing-and-dodgy-subscriptions-australia-s-new-unfair-trading-practices-act-explained)) and is good practice before then.
- **PRC-05 (Must):** Card surcharges are not added. Surcharging on eftpos, Mastercard and Visa debit, prepaid and credit cards was removed from 1 October 2026 ([RBA](https://rba.gov.au/media-releases/2026/mr-26-10.html)).
- **PRC-06 (Must):** Scarcity messages (for example "Tier 1 almost gone") are shown only when true and computed from live stock. No fake countdowns or invented urgency, which the same Act treats as a dark pattern.
- **PRC-07 (Should):** Admin can preview a pricing plan against a sales forecast to see revenue at each tier before publishing.
- **PRC-08 (Should):** Price changes are logged with the time and who made them, and the dashboard shows when each tier opened and closed.
- **PRC-09 (Could):** Demand-triggered tiers: the next tier opens early if sales in the last hour pass a set rate. Prices are still the fixed, published tier prices.
## Buying tickets (public website)

A patron can find the festival, choose tickets, name each holder and pay in a few minutes on a phone. Every ticket is tied to one named, verified person from the moment it is bought.

**Storefront and checkout**

- **PUB-01 (Must):** Mobile-first event page showing dates, line-up, ticket types, all-in prices, availability status and terms.
- **PUB-02 (Must):** Checkout steps: choose tickets, name every holder, sign in or create an account, pay, confirmation. Guest checkout is not offered, because every ticket needs a verified owner.
- **PUB-03 (Must):** Account creation verifies the buyer's mobile number by SMS one-time code and their email by link.
- **PUB-04 (Must):** Purchase limits per order, per account and per payment card, set per ticket type.
- **PUB-05 (Must):** Confirmation email and SMS with an order summary and a link to the tickets in the patron's account and wallet.
- **PUB-06 (Should):** Tickets can be added to Apple Wallet and Google Wallet.
- **PUB-07 (Should):** Embeddable ticket widget for the festival's own website, so buyers can start on the festival's site.

**Named tickets**

- **PUB-08 (Must):** Each ticket has a unique, non-guessable ticket ID and is assigned to one holder: full name, date of birth, and mobile number.
- **PUB-09 (Must):** The buyer can buy for others. Each other holder gets an invite by SMS or email to claim the ticket into their own account and verify their mobile. Until claimed, the ticket stays with the buyer.
- **PUB-10 (Must):** Children's tickets are held in the parent or guardian's account and linked to that adult.
- **PUB-11 (Must):** The ticket in the app shows the holder's name and ticket type, a rotating code (see [Ticket security](#ticket-security-and-anti-fraud)), and wristband exchange instructions.
- **PUB-12 (Should):** Name changes are allowed until a cut-off date set by the festival, with or without a fee, and always issue a new code.

**Patron account**

- **PUB-13 (Must):** View orders, tickets, receipts and wristband status; download tax invoices.
- **PUB-14 (Must):** Update contact details, with mobile changes re-verified by SMS code to both old and new numbers where possible.
- **PUB-15 (Must):** Request a refund where the terms allow, and start a transfer or resale.
## High-demand on-sale: queue, holds and preferences

When tickets go on sale, everyone who arrives is placed in a fair virtual queue and let into checkout at a rate the system can handle. Each person admitted gets their tickets reserved for a fixed time while they pay, so no one pays for tickets that turn out to be gone.

The queue also lets buyers state up front **how many tickets** they want and the **highest price tier** they will accept. When their turn comes, the system reserves the best match automatically, falling back to cheaper tiers if needed.

**Virtual queue**

- **QUE-01 (Must):** A waiting room opens before on-sale (for example 30 minutes). Everyone in the waiting room at on-sale time gets a random place, so arriving early or refreshing gives no advantage. Later arrivals join the back in arrival order.
- **QUE-02 (Must):** The queue shows position, estimated wait and stock status (for example "Tier 1 sold out, Tier 2 available"), updated at least every 30 seconds.
- **QUE-03 (Must):** Joining the queue requires a verified account (signed in, mobile verified) and passes a bot check. One queue place per account and per verified mobile number.
- **QUE-04 (Must):** A buyer can leave the page and return, or be notified by SMS or email when their turn is near, without losing their place. A place is held for 10 minutes after their turn arrives.
- **QUE-05 (Must):** Admission rate is set by the admin and throttled automatically if checkout or payment response times degrade.
- **QUE-06 (Must):** When stock that matches nobody's preference is gone, the queue tells remaining buyers straight away instead of making them wait.

**Purchase preferences**

- **QUE-07 (Must):** While waiting, a buyer sets: ticket types and quantity wanted (up to the limit), and the highest price tier they will accept (for example "up to Tier 2").
- **QUE-08 (Must):** At their turn, the system reserves tickets automatically: the cheapest open tier first, then each higher tier up to their maximum. If not all can be found within their limits, it reserves what it can and asks whether to proceed with fewer.
- **QUE-09 (Should):** Buyers can allow a split across tiers (for example 3 at Tier 1 and 1 at Tier 2) or require all tickets in one tier.

**Holds during checkout**

- **QUE-10 (Must):** Tickets are reserved for the buyer from the moment they are admitted, for a set time (default 10 minutes; one 5-minute extension if payment is in progress).
- **QUE-11 (Must):** Reserved stock is removed from sale and counted against capacity and tier limits. If the hold expires, the tickets return to stock straight away.
- **QUE-12 (Must):** The system can never sell more tickets than capacity, even under peak load. Stock is decremented in a single transactional store and tested under load (see [Performance](non-functional.md#performance-capacity-and-reliability)).
- **QUE-13 (Should):** Payment details can be saved to the account before on-sale, so checkout completes inside the hold.

**Waitlist**

- **QUE-14 (Should):** When a ticket type sells out, buyers can join a waitlist. Returned or cancelled tickets are offered to the waitlist in order, with a time-limited purchase link.
## Payments and settlement

We should not build a payment gateway. We integrate an existing Australian-licensed gateway, so card data never touches our servers and most of the PCI DSS burden sits with the provider. Ticket money settles into a dedicated, verified holding account and is paid out to the festival on an agreed schedule, net of fees and a refund reserve.

**Gateway choice (recommendation)**

| Option | Fit | Notes |
| --- | --- | --- |
| Stripe (with Connect) | Recommended for launch | Domestic online cards 1.65% + A$0.30 from 1 October 2026 ([Stripe](https://support.stripe.com/questions/updates-to-card-pricing-in-australia-from-october-2026)); hosted card fields, Apple Pay and Google Pay, fraud scoring, split payouts to the festival built in; negotiated rates possible at volume |
| Bank merchant facility via an Australian gateway (for example Fat Zebra or Tyro) | Review once volumes are known | Interchange-plus pricing with the festival's or our bank can undercut flat rates at high volume; more integration and contract work |
| PayTo / PayID account-to-account | Could add later | Lower cost than cards for large orders; less familiar to buyers |

The gateway shortlist and rates should be confirmed in quotes before build; only Stripe's published rate is cited here.

**Requirements**

- **PAY-01 (Must):** Card payments through the gateway's hosted fields or hosted page, so the platform qualifies for the lightest PCI DSS self-assessment (SAQ A). Card numbers are never stored, logged or seen by us.
- **PAY-02 (Must):** Visa, Mastercard, Amex, eftpos debit, Apple Pay and Google Pay. PayPal or buy-now-pay-later Should be offered, matching what the festival has today.
- **PAY-03 (Must):** 3-D Secure authentication applied on risky payments, and gateway fraud scoring with rules (block mismatched countries, high velocity per card).
- **PAY-04 (Should):** Least-cost routing on dual-network debit cards, sending them over eftpos where that is cheaper.
- **PAY-05 (Must):** Funds settle into a dedicated holding account used only for this festival's ticket money, separate from our operating account. Whether this is a trust account in our name or an account in the festival's name is a contract decision (see [Open questions](open-questions.md)).
- **PAY-06 (Must):** Bank account verification: the holding account and the festival's payout account are verified before any money moves (gateway account verification plus a micro-deposit or bank letter check).
- **PAY-07 (Must):** Changing a payout bank account needs two approvers (one ours, one the festival's), a verified call-back, and a 72-hour hold before the first payout to the new account. This blocks invoice and payment-redirection fraud.
- **PAY-08 (Must):** Every payment is reconciled automatically: order, gateway charge, settlement and bank deposit are matched daily, and unmatched items are flagged on the finance report.
- **PAY-09 (Must):** Payout schedule set per contract (for example weekly, or a set percentage before the event and the balance after), with a refund and chargeback reserve held back.
- **PAY-10 (Must):** Full and partial refunds back to the original payment method, including booking-fee rules, logged and reported.
- **PAY-11 (Must):** Chargeback handling: evidence pack generated automatically (order, holder verification, scan and wristband history), and the ticket is cancelled when a chargeback is raised.
- **PAY-12 (Must):** GST-compliant tax invoices issued for every order.
- **PAY-13 (Must):** Idempotent payment handling, so a double-click or a dropped connection never charges twice or issues duplicate tickets.
## Transfers, resale and refunds

Patrons who can't go can pass their ticket on only through the platform. Every change of hands cancels the old code, issues a new one, and requires the new holder to verify their own mobile number, so a resold or transferred ticket is as safe as a new one and touts gain nothing from screenshots.

- **RES-01 (Must):** Transfer to a friend: the holder enters the recipient's name and mobile; the recipient accepts and verifies in their own account; the old code is cancelled and a new code issued to the recipient.
- **RES-02 (Must):** Official resale with a chosen buyer: the seller shares a private link, the buyer pays through the platform, the seller is refunded on completion. Matches Moshtix Resale.
- **RES-03 (Must):** Ticket return to the festival: the holder lists the ticket and the platform resells it to the waitlist or general sale; the seller is paid only once it resells. Matches Moshtix Ticket Return.
- **RES-04 (Must):** Resale price is capped at face value by default, and can never exceed face value plus 10%. Victoria's Major Events Act bans resale above that for declared events, with fines up to $610,530 ([Victorian Government](https://djsir.vic.gov.au/ticket-scalping/about/faq)).
- **RES-05 (Must):** Transfer and resale fees, cut-off times (for example no transfers in the 24 hours before gates open) and per-person limits are set by the admin.
- **RES-06 (Must):** Tickets already exchanged for a wristband cannot be transferred or resold.
- **RES-07 (Must):** Refunds follow the festival's terms and the Australian Consumer Law: full refunds where the event is cancelled or significantly changed in a way the terms don't lawfully cover. The festival's current terms keep 10% on cancellation; that clause should be reviewed by the festival's lawyer.
- **RES-08 (Should):** Detect and report off-platform resale listings (for example scheduled searches of marketplaces for the festival name), so the festival can cancel tickets bought for touting under its terms.
- **RES-09 (Should):** Bulk event-cancellation tool: refund every order by rule in one run, with patron notifications and a finance report.
## Ticket security and anti-fraud

A ticket should be worthless to anyone except its named holder. Five layers do this: a code that changes every few seconds so screenshots and photocopies fail; a first-scan-wins rule so a code works only once; a check at the exchange desk that the person in front of staff is the registered holder; a wristband chip that cannot be cloned; and monitoring that spots touts and bots before the event.

| Threat | How it is stopped |
| --- | --- |
| Screenshot or photocopy of a ticket | Rotating code changes every 30 seconds; an old image is rejected |
| Friend uses a copy of your ticket | First scan wins; second scan shows where and when the first happened |
| Stolen or phished ticket | Holder must confirm on their registered phone at the exchange desk |
| Fake tickets bought from a tout | Only platform-issued, cryptographically signed codes scan; official resale is easy and capped |
| Bots buying in bulk at on-sale | Verified accounts only, bot checks, random queue order, per-person limits |
| Cloned or swapped wristband | Secure chip with per-tap cryptographic check; tamper-evident closure; band bound to one person |

**Rotating ticket codes**

- **SEC-01 (Must):** The ticket barcode in the app is a QR code that rotates every 30 seconds. Each code is digitally signed and time-stamped, so a scanner can check it is genuine and current without a network connection.
- **SEC-02 (Must):** Codes appear in the app only from a set time before the event (default 72 hours). Before then the ticket shows the holder and details, but no scannable code, which removes the window for selling screenshots.
- **SEC-03 (Must):** A ticket's code works in one app install at a time. Moving to a new phone requires signing in with an SMS code, which cancels the old install.
- **SEC-04 (Should):** Wallet passes (Apple and Google) use the wallets' own rotating or NFC pass features where available.
- **SEC-05 (Must):** Printed tickets are not offered by default. Where a patron has no smartphone, support issues a printed ticket only on request; it must be presented with photo ID matching the holder name, and staff see that it is a print ticket when it is scanned.

**First scan wins**

- **SEC-06 (Must):** Each ticket can be exchanged for a wristband exactly once. Every scanner shares a live record of used tickets; offline scanners sync within seconds when back online.
- **SEC-07 (Must):** A second scan is rejected with a clear on-screen alert: the original exchange time, desk and staff member, and the holder name, so staff can resolve it.
- **SEC-08 (Must):** Cancelled, refunded, transferred-away and charged-back tickets are rejected at scan with the reason shown.

**Holder verification at the exchange desk**

- **SEC-09 (Must):** When a ticket is scanned for wristband exchange, the holder confirms they are the owner by one of these, in order of preference: (1) a tap-to-approve push prompt in the app on their registered phone; (2) a 6-digit code sent by SMS to the registered mobile, which they read to staff; (3) photo ID matching the holder's name and date of birth, checked by staff.
- **SEC-10 (Must):** The scanner shows holder name, date of birth and ticket type, so staff can match them to the person and their ID.
- **SEC-11 (Must):** Age-restricted tickets (Adult 18+) require photo ID at exchange unless the holder completed online ID verification ([SEC-14](functional.md#ticket-security-and-anti-fraud)).
- **SEC-12 (Must):** Verification works with poor mobile coverage: the app can show an offline verification code generated from the ticket's secret, which the scanner can check without a network.
- **SEC-13 (Must):** Failed verification puts the ticket on hold, not cancelled, and routes the patron to a supervisor, who can override with a recorded reason.
- **SEC-14 (Could):** Optional online ID check before the event (licence or passport scan with a selfie match through a certified provider), giving a fast lane at the exchange desk and pre-verified 18+ status.

**Wristband security**

- **SEC-15 (Must):** Wristbands use secure NFC chips that prove they are genuine on every tap (for example NXP NTAG 424 DNA or MIFARE DESFire class chips), so a copied chip is rejected.
- **SEC-16 (Must):** Wristbands have a one-way, tamper-evident closure; a band that has been cut or loosened enough to remove is visibly damaged.
- **SEC-17 (Must):** A lost or damaged band is deactivated immediately when reported, and a replacement is issued only after holder verification. The old band is rejected at every gate and bar from then on.

**Monitoring and bots**

- **SEC-18 (Must):** Bot protection on account creation, queue entry and checkout: challenge tests, rate limits per IP address and device, and blocking of known data-centre traffic.
- **SEC-19 (Must):** Fraud rules flag: many accounts on one device or card, many tickets to one address, rapid transfers, and accounts created just before on-sale. Flags go to a review queue; tickets are not cancelled automatically without a person reviewing.
- **SEC-20 (Must):** Ticket terms allow the festival to cancel tickets bought or resold in breach of the terms, with a refund of face value.
- **SEC-21 (Should):** Account takeover protection: alerts to the old contact details on any change, new-device sign-in alerts, and passkey support.
## Wristband exchange, gates and the 18+ zone

Patrons scan their ticket once at the exchange desk, prove it's theirs, and walk away with a chipped wristband in their age group's colour. From then on the wristband is their ticket: it is tapped at every gate on the way in and out, and at the 18+ area and bars, so the festival knows who is on site and staff can tell an adult from a minor at a glance.

**Exchange desk**

- **WRB-01 (Must):** Staff scan the ticket, the holder verifies (SEC-09), staff pick a wristband of the colour the screen shows, tap it to the device to bind it to that ticket and person, and fit it. Target: under 45 seconds per person.
- **WRB-02 (Must):** Group exchange: a parent can exchange their own and their linked children's tickets in one transaction, with every child present.
- **WRB-03 (Must):** The scanner app runs on standard iOS and Android phones with NFC, plus dedicated rugged handhelds, and keeps working offline with automatic sync.
- **WRB-04 (Must):** Live counts per desk: exchanges done, average time, queue estimate, issues raised.
- **WRB-05 (Should):** Pre-encoded wristbands can be posted to patrons before the event for an extra fee, activated only after holder verification in the app.

**Wristband design**

| Wristband | Who | Colour (proposed) | Access |
| --- | --- | --- | --- |
| Adult | 18 and over, age verified | Festival to choose | All areas incl. 18+ zone and bars |
| Youth | 13 to 17 | Distinct colour | General areas; licensed areas only with guardian if the festival allows |
| Child | 12 and under | Distinct colour | General areas; linked to guardian's band |
| Day pass | Any age, one day | Day colour or printed day | Valid only on its day |
| Staff, artist, media | Accreditation | Separate colours | Zones as configured |

- **WRB-06 (Must):** Wristband colour is set by age group and printed with a large, clear 18+ mark on adult bands, so bar staff can see it from across the bar.
- **WRB-07 (Must):** Day-specific bands show the day in print and on the chip; a Saturday band is rejected on Sunday.
- **WRB-08 (Should):** Child bands carry the guardian's contact reference on the chip, so a lost child can be reunited by a quick tap without printing personal details on the band.

**Gates and in/out tracking**

- **WRB-09 (Must):** Every entry and exit is tapped, by handheld readers or fixed gate readers, and recorded with time and gate.
- **WRB-10 (Must):** Anti-passback: a band already inside cannot be used to enter again until it has exited, which stops bands being passed back over the fence.
- **WRB-11 (Must):** Live on-site count, per zone and overall, for crowd safety and licence capacity. Available to festival managers and the safety officer.
- **WRB-12 (Must):** Gate readers work offline and store taps until reconnected; anti-passback is enforced on each gate even when offline, and reconciled across gates when back online.
- **WRB-13 (Should):** Re-entry rules configurable per ticket type (for example no re-entry after 10 pm).
- **WRB-14 (Should):** Emergency headcount report: who is recorded inside, by zone, exportable in one click.

**18+ zone and bars**

- **WRB-15 (Must):** Zones can be set as 18+ only, under-18 with guardian, or open. A tap at a zone entrance shows green, amber (with guardian) or red.
- **WRB-16 (Must):** Bar staff can confirm a patron is 18+ by the band's colour and 18+ mark; a tap on a phone or reader confirms it is genuine and the band is valid. No name or personal detail is shown to bar staff.
- **WRB-17 (Must):** Staff can flag a band (for example intoxication or a refused-service incident) so the flag shows to other bar and zone staff on tap. Flags expire at the end of the day.
- **WRB-18 (Could):** Cashless payments on the wristband for bars and food, with top-up online. Not in the first release, but the chip and data model should allow it.
## Festival dashboard and reporting

The festival team logs in to a live dashboard that shows, at a glance, how many tickets have sold, how much money has come in, how sales compare with last year, and during the event how many people are on site and where.

**Sales view (before the event)**

- **DSH-01 (Must):** Headline figures: tickets sold, tickets remaining, gross revenue, net revenue after fees and refunds, by ticket type, day and tier. Updated within 1 minute of a sale.
- **DSH-02 (Must):** Charts: cumulative sales over time, daily sales, sales by ticket type and tier, and this year against last year aligned by days to the event.
- **DSH-03 (Must):** Capacity view per day and per venue or show, with percentage sold.
- **DSH-04 (Should):** Sell-out forecast from the current sales rate, with the date each tier is likely to close.
- **DSH-05 (Should):** Buyer insights: postcode and state map, age-group mix, first-time versus returning buyers, promo-code and campaign performance.
- **DSH-06 (Must):** On-sale live view: queue length, admission rate, checkout conversion, holds active, sales per minute.

**Event view (during the festival)**

- **DSH-07 (Must):** Wristbands exchanged against tickets sold, by desk and hour.
- **DSH-08 (Must):** Live on-site count overall and by zone, with entries and exits per gate per hour.
- **DSH-09 (Must):** Security events: duplicate scans, failed verifications, deactivated bands, flagged bands.

**Reports and finance**

- **DSH-10 (Must):** Downloadable reports (CSV and PDF): orders, attendees, ticket sales, refunds, transfers and resales, payouts and fees, scan and gate logs.
- **DSH-11 (Must):** Settlement statement per payout period: gross sales, refunds, gateway fees, platform fees, reserve held, amount paid.
- **DSH-12 (Should):** Scheduled reports emailed daily or weekly to nominated festival staff.
- **DSH-13 (Must):** Patron personal data appears only for roles granted it; exports containing personal data are logged.
- **DSH-14 (Could):** Data feed (API) for the festival's own analytics or CRM.
## Communications and support

Patrons hear from the platform at every step that matters, by email and SMS, and can reach a person when something goes wrong.

- **COM-01 (Must):** Transactional messages: order confirmation, ticket claim invites, transfer and resale notices, code-release reminder, exchange-desk times and location, refund confirmations.
- **COM-02 (Must):** SMS delivered through an Australian-registered sender ID, with delivery tracking and fallback to email.
- **COM-03 (Must):** Festival broadcasts to all ticket holders or a segment (for example "Saturday ticket holders") for schedule changes, weather and safety notices. Marketing messages are sent only with opt-in consent and include unsubscribe, as the Spam Act requires.
- **COM-04 (Must):** Help centre with FAQs, and a support inbox with ticket tracking for our support team, linked to the patron's orders.
- **COM-05 (Should):** Live support hours extended during on-sale and festival weekend.
- **COM-06 (Must):** Message templates editable by the admin, with the festival's branding.
