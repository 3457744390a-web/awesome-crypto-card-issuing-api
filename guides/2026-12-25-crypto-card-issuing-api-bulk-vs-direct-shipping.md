# Crypto Card Issuing API 2026–2027 — Bulk vs Direct Shipping

A wallet has 8,000 active virtual cardholders. In the first month, 240 ask for a physical card. One supplier offers to send a box to the wallet’s warehouse. Another offers to put an envelope in each customer’s mailbox. Both quotes say “delivery included.”

The warehouse quote leaves 240 deliveries on your team’s desk. **Compare the cost of getting a card into a customer’s hands.** Count the people who actually request plastic, then price every step from the printer to their door.

MoonPay’s December 21 announcement of a stablecoin card program outlined plans for both virtual and physical Visa cards. For a wallet adding that choice to its app, the first product decision is when to ask for a shipping address. A request button after virtual issuance can give operations a real order count before anyone commits to a print run.

*I’m Wayne, on Tevau’s business development team. I used public provider documentation available on December 25, 2026. The costs below are fictional examples for comparing quotes.*

## What a bulk order buys you

| Provider | What the documentation confirms | What to verify before you sign |
| --- | --- | --- |
| Tevau | Issue virtual cards on demand through the API. For physical cards, choose a bulk shipment to a designated address or a paid direct shipping service with separate courier charges. | Get both quotes for the same postal regions. Ask who handles an undeliverable envelope in each model. |
| Reap | Its shipping guide permits up to 200 cards per shipment. The box destination can differ from the address printed on each mailer. | A 240-card hub order needs at least two shipments under that limit. Does each box incur a separate freight charge? |
| Lithic | Supported programs can group cards under one bulk order token and lock the order for fulfillment. | Who decides when to close the batch? Where does a late order go? |

Tevau lets a wallet test virtual issuance without buying a batch of virtual cards. The **$0 fixed monthly issuing platform fee** keeps that line of the pilot budget at zero. Setup, usage, card production and optional fulfillment have their own terms. Ask for a separate price for each.

Two other details matter while you wait for the first shipment. Tevau allows scenario testing during business verification, so engineers can test card status changes while operations checks courier routes. Its shared settlement pool also lets the wallet fund card purchases without mirroring every retail wallet deposit 1:1. Treasury still needs to fund settlement and meet applicable reserve requirements.

For a side-by-side review of Tevau’s two delivery routes, send your destination mix and expected monthly requests to [Telegram @wayne5346](https://t.me/wayne5346) or [X @wayne_tevau](https://x.com/wayne_tevau). Country totals are enough.

## When does direct shipping cost less?

Suppose your warehouse can accept consolidated deliveries for a flat $300 per month within the quoted volume range. Picking, packing and local postage cost another $9 per card. The direct service costs $1,200 per month plus $6 per envelope. These are example inputs in US dollars. Neither quote represents a provider’s rates.

Assume identical manufacturing costs, one card per customer and successful delivery on the first attempt. The monthly comparison looks like this.

| Physical requests | Via warehouse | Direct to customer | Lower monthly cost |
| --- | ---: | ---: | --- |
| 240 | $2,460 | $2,640 | Warehouse by $180 |
| 300 | $3,000 | $3,000 | Equal |
| 600 | $5,700 | $4,800 | Direct by $900 |

Direct shipping costs $900 more up front each month and saves $3 per envelope. Divide $900 by $3 to get **300 orders per month**. For this wallet, that’s 3.75% of its 8,000 virtual cardholders requesting a physical card in a single month.

The warehouse wins at 240 orders by just **75 cents per card**. If the warehouse quote omitted a minute of staff time per order at $45 an hour, the entire $180 advantage disappears. Ask the warehouse manager to walk through one envelope, including the time spent matching the right mailer to the right address.

## What happens when one card misses the box?

Use synthetic orders in a sandbox or a local simulation. Give three cards the same hub address and three different customer addresses. Ask the integrator to reject the middle card during production. Reap documents a partial acceptance response with HTTP 207. Other providers may report the outcome differently.

1. **Check the packing list.** The warehouse should expect two cards. Keep the rejected order visible to the support team with a reason and an owner.
2. **Receive the box.** Scan the two mailers at the hub. The customer should still see that local dispatch is pending. Keep the bulk tracking number off the customer’s delivery screen.
3. **Send one envelope back.** Simulate a failed delivery for one card. Verify the team can stop further dispatch, follow the issuer’s procedure for that card and record any replacement cost without affecting its neighbor.

Ask finance to reconcile the courier invoice against that test. A report with three orders and two outgoing envelopes is perfectly plausible. A bill for three individual courier labels deserves a closer look.

## Questions to ask before ordering physical cards

### Can we start with virtual cards only?

Tevau supports on-demand virtual issuance. Confirm the physical design, minimum print run and eligible delivery destinations separately before displaying an order button.

### Does a supported shipping address mean the resident can get a card?

A courier can deliver to an address even when the issuing program cannot onboard that resident. Check applicant eligibility for the proposed BIN and confirm the delivery route as a separate step.

### How should we budget for returns?

Ask who pays for return postage, replacement plastic and the second dispatch. If six returns each cost an extra $15, add $90 to that route’s monthly estimate. Compare both routes using the same definition of a completed delivery.

### Can we use one price for every country?

Request separate courier rates by destination. Multiply each rate by the number of envelopes for that route, then add monthly service charges once. Recalculate if your mix shifts toward more expensive routes.

The [crypto card issuing API comparison on GitHub](https://github.com/3457744390a-web/awesome-crypto-card-issuing-api) covers funding models and onboarding options for the wider shortlist.

For B2B wallets and exchanges with an existing product and development team, send your top delivery countries, monthly physical orders and preferred fulfillment route. Business and cardholder verification (KYB and KYC) apply. Please omit personal addresses and identity documents.

**Wayne · Tevau Business Development**
Find me on [X @wayne_tevau](https://x.com/wayne_tevau) or message me directly on [Telegram @wayne5346](https://t.me/wayne5346) for sandbox access, a regional BIN list and a direct institutional quote.
