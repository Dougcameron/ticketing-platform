# Port Fairy Festival Ticketing Platform: Requirements

Requirements for a ticketing platform we will build and run as a managed service for a multi-day music festival in Port Fairy, Victoria, replacing the festival's current Moshtix setup.

> Converted from the [requirements spec](https://claude.ai/artifact/9euPWp11rzwDTWPoSTpP5h) (version of 9 December 2026). Requirement IDs and priorities are unchanged.

## Purpose and scope

We will build and run our own ticketing platform as a managed service for a multi-day music festival in Port Fairy, Victoria, replacing the festival's current Moshtix setup. This document sets out what the platform must do (functional requirements) and how well it must do it (non-functional requirements), so it can be priced, designed and signed off with the festival.

It is written for two readers. The festival team can read the plain-language lead at the top of each section; the build team works from the numbered requirements underneath.

**In scope:** event setup, ticket types and pricing, online sales, the high-demand queue, payments and settlement, transfers and resale, ticket security, gate scanning and wristband exchange, RFID/NFC wristbands with in/out and 18+ zone control, the festival's dashboard, and patron communications.

**Out of scope for now:** cashless bar and food payments on the wristband, reserved seating maps, and artist or staff accreditation. The platform design leaves room for each (see [Open questions](open-questions.md)).

**Priority key** used on every requirement:

| Priority | Meaning |
| --- | --- |
| Must | Needed for the first festival on the platform |
| Should | Strongly wanted for launch; can slip one release with an agreed workaround |
| Could | Valuable later; design should not block it |

Requirement IDs (for example TKT-04) are stable, so the festival and the build team can reference them in quotes, tests and contracts.

## Documents

| Document | Contents |
| --- | --- |
| [Moshtix baseline](baseline.md) | What the festival has today and what the new platform adds. |
| [Functional requirements](functional.md) | What the platform must do. |
| [Non-functional requirements](non-functional.md) | How well it must do it: performance, reliability, security, privacy, compliance and accessibility. |
| [Architecture and delivery](architecture-and-delivery.md) | What we build versus buy, and the three releases. |
| [Open questions](open-questions.md) | Decisions still needed from the festival that change cost or scope. |

## Requirement index

167 numbered requirements: 133 Must, 29 Should, 5 Could.

| Prefix | Area | Total | Must | Should | Could | Where |
| --- | --- | --- | --- | --- | --- | --- |
| ROL | Users and roles | 5 | 4 | 1 | 0 | [functional.md](functional.md) |
| ADM | Event setup | 12 | 10 | 2 | 0 | [functional.md](functional.md) |
| TKT | Ticket types and categories | 10 | 7 | 2 | 1 | [functional.md](functional.md) |
| PRC | Pricing | 9 | 6 | 2 | 1 | [functional.md](functional.md) |
| PUB | Buying tickets | 15 | 12 | 3 | 0 | [functional.md](functional.md) |
| QUE | High-demand on-sale | 14 | 11 | 3 | 0 | [functional.md](functional.md) |
| PAY | Payments and settlement | 13 | 12 | 1 | 0 | [functional.md](functional.md) |
| RES | Transfers, resale and refunds | 9 | 7 | 2 | 0 | [functional.md](functional.md) |
| SEC | Ticket security; security requirements | 26 | 22 | 3 | 1 | [functional.md](functional.md), [non-functional.md](non-functional.md) |
| WRB | Wristbands, gates and 18+ zone | 18 | 13 | 4 | 1 | [functional.md](functional.md) |
| DSH | Dashboard and reporting | 14 | 10 | 3 | 1 | [functional.md](functional.md) |
| COM | Communications and support | 6 | 5 | 1 | 0 | [functional.md](functional.md) |
| NFR | Performance, capacity and reliability | 7 | 6 | 1 | 0 | [non-functional.md](non-functional.md) |
| PRV | Privacy | 5 | 5 | 0 | 0 | [non-functional.md](non-functional.md) |
| ACC | Accessibility | 4 | 3 | 1 | 0 | [non-functional.md](non-functional.md) |

SEC-01 to SEC-21 cover ticket security and anti-fraud (functional); SEC-22 to SEC-26 are the platform security requirements (non-functional).

## Sources

- [Port Fairy Folk Festival FAQs](https://portfairyfolkfestival.com/faqs)
- [Moshtix: Resale and Ticket Return](https://tixsupport.moshtix.com.au/hc/en-au/articles/46379523948177-What-is-the-difference-between-Resale-and-Ticket-Return)
- [Moshscan on the App Store](https://apps.apple.com/au/app/moshscan/id1576855604)
- [Australasian Leisure Management: Moshtix organiser marketing tool](https://ausleisure.com.au/news/moshtix-launches-market-first-solution-for-venues-and-event-organisers)
- [Stripe: Australian card pricing from October 2026](https://support.stripe.com/questions/updates-to-card-pricing-in-australia-from-october-2026)
- [Reserve Bank of Australia: surcharging conclusions](https://rba.gov.au/media-releases/2026/mr-26-10.html)
- [Victorian Government: ticket scalping FAQ](https://djsir.vic.gov.au/ticket-scalping/about/faq)
- [Clayton Utz: Unfair Trading Practices Act 2026 explained](https://www.claytonutz.com/insights/2026/october/dark-patterns-drip-pricing-and-dodgy-subscriptions-australia-s-new-unfair-trading-practices-act-explained)
- [Gilbert + Tobin: automated decision-making transparency](https://www.gtlaw.com.au/insights/automated-decision-making-transparency-under-the-privacy-act)
