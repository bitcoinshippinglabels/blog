---
title: "Who Gets a Prepaid Return? A BTC Postage Return-Label Policy Sheet"
date: 2026-12-11
excerpt: ""
keywords: ["btc postage"]
category: "crypto-shipping"
author: "Bitcoin Shipping Labels"
---

Post-holiday returns go smoother when the rule for who pays return shipping is written down before the first request lands. If you already buy btc postage for outbound orders, return labels come from the same place, so the open question is when to send one.

The label itself is ordinary. You create it at [https://www.bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com) with the buyer's address as "from" and yours as "to." The PDF looks like any other carrier label, and nothing on it mentions crypto.

## An example policy sheet

Keep it short enough to apply without thinking. A plain-text block in your support wiki or shop repo works:

```
return_policy:   # example only, adapt to your shop
  prepaid_label:
    - arrived damaged or defective
    - wrong item, size or color shipped
    - missing parts
  buyer_ships_back:
    - changed mind
    - wrong size ordered (size chart was correct)
  needs_review:
    - high-value item
    - repeat returner
```

In this example, shop-fault returns get a prepaid label, buyer-preference returns ship back at the buyer's cost with your address and packing instructions, and anything odd goes to review before you spend money. Treat it as a starting template. Consumer protection law in your buyers' countries and the rules of any marketplace you sell on can decide who pays for return shipping, so check those before you publish your own version.

## Logging each return label

Every prepaid return should leave a trail:

1. Order number and reason code from the sheet.
2. Carrier, service and tracking number.
3. Date the label was sent to the buyer.
4. Packed weight and box dimensions used for the quote. Get these from the buyer, since carriers charge by weight and size.
5. Status: scanned, delivered, or unused.

A free account helps if you buy btc postage regularly, because it keeps label history in one place. A prepaid credit balance also means you aren't waiting on a blockchain payment every time a buyer needs a label. One network fee for the deposit instead of one per label.

## When the buyer never ships it

Plenty of buyers decide to keep the item. So what happens to the label? Check your log weekly for any with no carrier scan. Unused labels the carrier hasn't scanned can be refunded as account credits for future purchases. Trusted Partners handle that themselves in their account; everyone else messages support with the tracking number. Mark "refund requested" in the status column so nobody asks twice.

If your support staff hasn't made a label before, the [step-by-step how-it-works guide](https://www.bitcoinshippinglabels.com/how-it-works) covers addresses, box size, payment and downloading the PDF.

Get a quote for your next return label at [bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com).

## Related reading

- [Step-by-Step: How to Buy Your First Shipping Label with Bitcoin](https://write.as/co275mh2qyolft6q)
- [From Packed Parcel to Printed Label With Bitcoin](https://bitcoinshippinglabels.ghost.io/from-packed-parcel-to-printed-label-with-bitcoin/)

---

*Originally published on [Bitcoin Shipping Labels](https://www.bitcoinshippinglabels.com) - Pay for shipping with cryptocurrency.*
