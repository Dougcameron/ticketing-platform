# Non-functional requirements

> Converted from the [requirements spec](https://claude.ai/artifact/9euPWp11rzwDTWPoSTpP5h) (version of 9 December 2026). Requirement IDs and priorities are unchanged.

## Performance, capacity and reliability

The platform must stay up and fair during the on-sale rush and keep working at the gates even if the internet drops. The load figures below are design targets to size and test against; they should be confirmed once the festival shares past on-sale traffic.

| Measure | Target |
| --- | --- |
| People in the waiting room at on-sale | 50,000 concurrent, with no degradation |
| Checkout throughput | 500 completed orders per minute sustained |
| Overselling | Zero, under any load or failure |
| Page response (storefront, queue status) | 95% under 1 second at peak |
| Ticket scan to result | Under 1 second, online or offline |
| Wristband tap at gate | Under 300 milliseconds |
| Availability, on-sale and festival days | 99.95% |
| Availability, other times | 99.9% |
| Data loss on failure | No paid order lost; recovery point under 1 minute |
| Recovery after a regional outage | Under 1 hour |

- **NFR-01 (Must):** The storefront and waiting room are served from a content delivery network and scale out automatically; the queue absorbs traffic so checkout and the stock database only see the admitted rate.
- **NFR-02 (Must):** Load test at 2 times the target before every on-sale, including a payment-gateway slowdown scenario, with results signed off.
- **NFR-03 (Must):** Hosted in Australian regions across at least two availability zones, with automated failover and daily tested backups.
- **NFR-04 (Must):** Gate and exchange devices work fully offline for at least 12 hours with a local copy of valid tickets and bands, and sync when a connection returns. Each site has a local wireless network with a 4G or satellite backup.
- **NFR-05 (Must):** Monitoring and alerting on queue, checkout, payments, scanning and sync, with an on-call engineer during on-sale and festival days.
- **NFR-06 (Must):** A frozen change window: no deployments 48 hours before on-sale or during the festival, except emergency fixes.
- **NFR-07 (Should):** A tested runbook for each failure: gateway down, SMS provider down, scanner sync failure, mass wristband fault.
## Security, privacy and compliance

The platform holds names, birth dates, phone numbers, movement data and, for some patrons, ID checks, including data about children. It must be built to Australian privacy law and card-industry standards from day one, and collect no more than the festival actually needs.

| Rule | What it means for the platform |
| --- | --- |
| Privacy Act 1988 and the Australian Privacy Principles | Collection notice at sign-up; privacy policy; use data only for ticketing, safety and agreed purposes; access and correction on request; data held in Australia |
| Notifiable Data Breaches scheme | Breach response plan; notify the OAIC and affected patrons of an eligible breach |
| Automated decision transparency (APP 1.7, from 10 December 2026) | Privacy policy must describe decisions made by software using personal data, for example fraud flags or queue bot blocking ([Gilbert + Tobin](https://www.gtlaw.com.au/insights/automated-decision-making-transparency-under-the-privacy-act)) |
| PCI DSS v4 | Use hosted payment fields (SAQ A); annual self-assessment; quarterly scans of the payment pages |
| Australian Consumer Law | Accurate pricing and descriptions; refund rights that terms cannot remove; no misleading scarcity claims |
| Unfair Trading Practices Act 2026 (from 1 July 2027) | All mandatory fees shown with the headline price; no dark patterns such as false urgency ([Clayton Utz](https://www.claytonutz.com/insights/2026/october/dark-patterns-drip-pricing-and-dodgy-subscriptions-australia-s-new-unfair-trading-practices-act-explained)) |
| Card surcharge removal (from 1 October 2026) | No surcharges on eftpos, Mastercard or Visa cards ([RBA](https://rba.gov.au/media-releases/2026/mr-26-10.html)) |
| Victorian Major Events Act 2009 | Resale capped at face value plus 10% if the event is declared; resale listings show face value ([Victorian Government](https://djsir.vic.gov.au/ticket-scalping/about/faq)) |
| Spam Act 2003 | Marketing email and SMS only with consent, with sender identity and unsubscribe |
| Disability Discrimination Act 1992 | Website and app meet WCAG 2.2 level AA; Companion Card honoured; accessible options at the exchange desk |
| Victorian liquor licensing | 18+ status shown reliably at bars and licensed zones, in line with the festival's licence conditions |

**Security requirements**

- **SEC-22 (Must):** All data encrypted in transit (TLS 1.2 or later) and at rest; secrets in a managed key vault; ticket-signing keys in a hardware security module or managed key service.
- **SEC-23 (Must):** Independent penetration test before the first on-sale and annually, covering the website, app, scanner app, APIs and wristband system.
- **SEC-24 (Must):** Least-privilege access for our staff to production; all access logged and reviewed monthly.
- **SEC-25 (Must):** Secure development: code review, dependency scanning, and OWASP Top 10 and OWASP API Top 10 testing in the build pipeline.
- **SEC-26 (Should):** Align operations with ISO 27001 controls, and work toward certification if more clients are added.

**Privacy requirements**

- **PRV-01 (Must):** Collect only what each purpose needs: date of birth for age bands, mobile for verification, ID only when age or identity must be proven.
- **PRV-02 (Must):** ID images from online ID checks are not kept by us; we keep only the result (verified, date, method).
- **PRV-03 (Must):** Retention schedule: gate movement data deleted or de-identified 90 days after the event; orders and financial records kept 7 years for tax; accounts deletable on request outside those records.
- **PRV-04 (Must):** Children's data (12 and under) is collected only from the parent or guardian and is visible only to them and authorised staff.
- **PRV-05 (Must):** Data-sharing terms with the festival set out who controls patron data, what the festival may use it for, and how marketing consent is captured.

**Accessibility requirements**

- **ACC-01 (Must):** Storefront, queue, account and ticket screens meet WCAG 2.2 AA, tested with screen readers on iOS and Android.
- **ACC-02 (Must):** Queue and hold timers can be extended for patrons who need more time, without losing their tickets.
- **ACC-03 (Must):** Accessibility needs captured at purchase (wheelchair access, Auslan, quiet space) and visible to the festival's access team.
- **ACC-04 (Should):** An assisted-booking phone line for patrons who can't use the website.
