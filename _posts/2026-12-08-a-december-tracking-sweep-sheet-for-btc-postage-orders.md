---
title: "A December Tracking Sweep Sheet for BTC Postage Orders"
date: 2026-12-08
excerpt: ""
keywords: ["btc postage"]
category: "crypto-shipping"
author: "Bitcoin Shipping Labels"
---

December gift orders pile up fast. If you're buying btc postage for dozens of parcels a week, printing labels is the easy part. Knowing which boxes actually moved is harder.

The fix is a plain sheet and a sweep you run once a day.

## The sheet

One row per parcel:

| Column | What goes in it |
|---|---|
| order | your shop's order number |
| buyer | the name or handle you message |
| carrier | USPS, UPS, FedEx, DHL Express, Canada Post |
| tracking | the number from the label PDF |
| shipped | the date you handed it off |
| last_scan | the date of the latest tracking event |
| status | one of the codes below |
| next | what you owe the buyer, if anything |

Short status codes keep it scannable:

- **LABEL**: printed, no carrier scan yet
- **MOVING**: new scan since the last sweep
- **QUIET**: no new scan past your threshold
- **OUT**: out for delivery
- **DONE**: delivered
- **PROBLEM**: exception, return to sender or address issue
- **VOID**: label won't be used

Add the row the moment you print a btc postage label from [BitcoinShippingLabels.com](https://www.bitcoinshippinglabels.com). Buying from a prepaid account balance? Your label history is already there to copy from.

## The daily sweep

Pick a fixed time and work top to bottom, skipping DONE and VOID rows.

1. Open the [package tracking page](https://www.bitcoinshippinglabels.com/track). It needs no login, so a helper can run the sweep too.
2. Paste each number, then update last_scan and status.
3. Filter for LABEL rows shipped a day or more ago. The box might still be on your shelf, or the drop-off scan got skipped. Check the shelf first.
4. Filter for QUIET. Set your own threshold. A couple of business days is a sane starting point in December, longer for international parcels. Message those buyers before they message you: tracking hasn't updated, here's the number, you're watching it.
5. Message PROBLEM buyers the same day and add a note under next.

Sort by status, and the rows that need a human float to the top.

## Leftover labels

Some LABEL rows never get scanned because the order was cancelled or repacked. Unused labels the carrier hasn't scanned can be refunded as account credits. Trusted Partners handle it in their account. Everyone else messages support with the tracking number. Then mark the row VOID so it stops showing up.

The label looks like any other carrier label and doesn't say it was paid with crypto, so your follow-up messages read like any shop's.

Buying labels for your next batch? Compare rates on [bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com) before you print. Commercial carrier rates there run up to 4x cheaper than retail shipping prices.

## Other posts on this

- [Private logistics for small shippers who pay in crypto](https://write.as/om91cy0x42z06d4y)
- [Crypto shipping labels: how should small sellers budget postage for a preorder launch?](https://bitcoinshippinglabels.ghost.io/crypto-shipping-labels-how-should-small-sellers-budget-postage-for-a-preorder-launch/)

---

*Originally published on [Bitcoin Shipping Labels](https://www.bitcoinshippinglabels.com) - Pay for shipping with cryptocurrency.*
