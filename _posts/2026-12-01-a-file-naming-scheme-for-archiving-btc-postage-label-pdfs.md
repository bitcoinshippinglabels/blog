---
title: "A File-Naming Scheme for Archiving BTC Postage Label PDFs"
date: 2026-12-01
excerpt: ""
keywords: ["btc postage"]
category: "crypto-shipping"
author: "Bitcoin Shipping Labels"
---

Buy a few dozen btc postage labels during the holiday rush and your downloads folder fills up with PDFs that all look the same. Then a buyer asks for a reprint, or a parcel sits unshipped and you want it refunded, and you're opening files one at a time to find the right one.

A naming convention fixes that, and it only takes a few seconds per download. The labels come as standard 4x6 PDFs, so they're easy to rename and file. If you're new to the service, [learn more at BitcoinShippingLabels.com](https://www.bitcoinshippinglabels.com).

## The filename

Build every name from three things you control: the ship date, the carrier and your own order reference. Add the service if you mix them.

```
YYYY-MM-DD_carrier_yourref_service.pdf
2025-12-08_usps_SHOP1042_priority.pdf
2025-12-08_canadapost_SHOP1043_expedited.pdf
```

A few rules keep it sortable:

- Put the ISO date first so files sort chronologically in any file manager.
- Use one lowercase slug per carrier: `usps`, `ups`, `fedex`, `dhl`, `canadapost`.
- Use your shop's order number and never the buyer's name. That keeps addresses out of filenames, sync logs and screenshots.
- No spaces. Underscores between fields, hyphens inside the date.

## The folders

```
labels/
  2025/
    2025-12/
      2025-12-08/
  _refunded/
```

Make one folder per ship day inside a month folder. When a label gets refunded, move the PDF into `_refunded/` so it can't be printed by mistake. Unused labels the carrier hasn't scanned can be refunded as account credit, and support will ask for the tracking number. That's one more reason to keep a log.

## A sidecar log

Keep a plain spreadsheet of your own next to the folders. It's for your records only and isn't an upload format. Give it one row per label with the date, your ref, the carrier, the tracking number, and the order ID from checkout. Labels can be recovered later with that order ID or the email you used, so writing it down covers you if a PDF goes missing.

If you'd rather not depend only on local files, a free account keeps label history, and buying from a prepaid crypto balance means you aren't waiting on a separate blockchain payment for each label in a busy week. Shops on WooCommerce that want this data in one place can look at [building a custom WooCommerce crypto shipping dashboard](https://www.bitcoinshippinglabels.com/blog/woocommerce-crypto-shipping-custom-dashboard).

Set up the folders before the rush, then buy your btc postage. Get a quote at the [Bitcoin Shipping Labels site](https://www.bitcoinshippinglabels.com) and rename the first PDF as soon as it lands.

## Keep reading

- [From Packed Parcel to Printed Label With Bitcoin](https://bitcoinshippinglabels.ghost.io/from-packed-parcel-to-printed-label-with-bitcoin/)
- [Step-by-Step Guide: How to Buy Your First Shipping Label with Bitcoin](https://telegra.ph/Step-by-Step-Guide-How-to-Buy-Your-First-Shipping-Label-with-Bitcoin-02-14)

---

*Originally published on [Bitcoin Shipping Labels](https://www.bitcoinshippinglabels.com) - Pay for shipping with cryptocurrency.*
