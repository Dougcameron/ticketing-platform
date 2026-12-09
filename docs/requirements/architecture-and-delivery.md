# Architecture and delivery

> Converted from the [requirements spec](https://claude.ai/artifact/9euPWp11rzwDTWPoSTpP5h) (version of 9 December 2026). Requirement IDs and priorities are unchanged.

## Suggested architecture: what we build and what we buy

We build only what makes this platform different: the queue, ticket rules, named tickets, wristband logic and the festival's dashboard. Everything that is regulated, commodity or hardware is bought from an established provider.

```mermaid
flowchart TB
    subgraph apps[" "]
        direction LR
        web["Website and app<br/>patrons buy and hold"]
        dash["Festival dashboard<br/>sales and gate counts"]
        admin["Admin console<br/>event and price setup"]
        scan["Scanner app<br/>desks and gates"]
    end
    subgraph core["Built by us: the ticketing core"]
        direction LR
        queue["Queue and holds<br/>random order, holds"]
        orders["Orders and pricing<br/>tiers, refunds"]
        tickets["Named tickets<br/>rotating codes, SMS"]
        bands["Wristbands, gates<br/>in/out, 18+ zones"]
    end
    subgraph bought["Bought in: existing providers"]
        direction LR
        pay["Payment gateway<br/>cards, Apple Pay"]
        sms["SMS and email<br/>codes and notices"]
        cdn["CDN and bot shield<br/>absorbs on-sale rush"]
        nfc["NFC wristbands<br/>secure chips, readers"]
    end
    holding["Holding account<br/>verified, segregated"]
    fest["Festival account<br/>dual-approved changes"]
    web --> core
    dash --> core
    admin --> core
    scan --> core
    core -- uses --> bought
    pay -- settles --> holding
    holding -- "payouts, net of fees" --> fest
```

_Figure: We build the ticketing core and buy in payments, messaging and wristbands._

Four apps sit on one shared ticketing core; the core calls bought-in services, and ticket money flows from the gateway to a verified holding account and on to the festival.

| Component | Build or buy | Why |
| --- | --- | --- |
| Payment gateway | Buy | Licensing, PCI DSS and fraud tools come with it |
| Virtual queue | Build, or buy a waiting-room service | Our tier-preference logic (QUE-07 to QUE-09) is custom; a bought waiting room can sit in front of it |
| SMS and email delivery | Buy | Carrier relationships and deliverability |
| Bot protection and CDN | Buy | Needs global threat data we can't gather ourselves |
| Online ID check (optional) | Buy | Certified document and face-match providers |
| NFC wristbands and readers | Buy hardware; build the software | Chips and readers are commodity; binding, zones and anti-passback are ours |
| Ticketing core, dashboard, scanner app | Build | This is the product we are selling to the festival |
## Delivery phases

Deliver in three releases so the festival can sell its next event on the new platform without waiting for every feature. The order matters because tickets go on sale months before the gates open.

1. **Release 1, on-sale ready:** event setup, ticket types and tiers, named tickets, accounts with SMS verification, payments and settlement, queue and holds, festival sales dashboard, transfers, refunds. Gate: load test and penetration test passed, payments reconciled in a dry run.
2. **Release 2, event ready:** rotating codes, scanner app with holder verification, wristband binding, gates with in/out and anti-passback, 18+ zone checks, event-day dashboard, offline operation. Gate: full-scale rehearsal with real devices and wristbands on a test site.
3. **Release 3, improvements:** official resale and ticket return, waitlist, purchase preferences in the queue, forecasts, ad-platform tracking, wallet passes, optional online ID check.

Purchase preferences (QUE-07 to QUE-09) can move into Release 1 if the festival expects a sell-out on day one.
