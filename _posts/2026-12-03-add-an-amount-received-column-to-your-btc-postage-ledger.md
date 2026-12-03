---
title: "Add an Amount-Received Column to Your BTC Postage Ledger"
date: 2026-12-03
excerpt: ""
keywords: ["btc postage"]
category: "crypto-shipping"
author: "Bitcoin Shipping Labels"
---

If you track btc postage in a spreadsheet, there's probably one column doing all the work: "paid." That holds up fine until an invoice comes up short and the row says paid anyway.

One possible cause is an exchange withdrawal. Some exchanges subtract their withdrawal fee from the amount you type, so the payment address receives less than you entered. At the [Bitcoin Shipping Labels site](https://www.bitcoinshippinglabels.com), the amount that arrives has to cover the full invoice. A ledger with a single "paid" figure can't show you where the gap came from.

## Split one number into separate fields

| Field | What it holds | Where you get it |
|---|---|---|
| Invoice amount | Exact crypto due shown at checkout | Checkout page |
| Amount typed | What you entered in the send or withdrawal form | Wallet or exchange history |
| Amount received | What actually landed at the payment address | Block explorer, by txid |
| Network fee | Fee your self-custody wallet paid | Your wallet's transaction details |
| Exchange withdrawal fee | Fee the exchange charged you | Exchange withdrawal record |

Keep fees out of the postage cost. A self-custody wallet's network fee is paid on top and goes to the network, not to us. Bitcoin fees also swing with transaction size and network demand. For exchange sends, use the exchange's own record. Exchanges often batch withdrawals, so the fee an explorer shows can cover the whole batch rather than your single withdrawal.

Two derived columns make problems obvious:

```
gap_typed_vs_received = amount_typed - amount_received
shortfall             = invoice_amount - amount_received   # should be <= 0
```

Any positive shortfall means the invoice wasn't covered. If the gap shows up on every row from one exchange and matches its withdrawal fee, you've found the pattern.

## Before you hit withdraw

- Check if your exchange deducts its fee from the typed amount or adds it on top.
- Look at the final "you will receive" figure on the withdrawal screen. If it's below the invoice amount, raise the typed amount until that figure covers the invoice.
- Confirm the coin and network match what checkout asked for.
- Log the txid and order ID in the same row. The order ID or email lets you recover the label later, and the recovery link under the QR code is worth saving too.

If you buy a lot of btc postage, a prepaid credit balance in a free account simplifies the sheet. You log one deposit row with one network fee, then labels draw from the balance without a blockchain payment each time. The [FAQ on payments and accounts](https://www.bitcoinshippinglabels.com/faq) covers the details.

Compare rates on your next parcel at [https://www.bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com), with commercial carrier rates up to 4x cheaper than retail shipping prices, then fill in every column once the payment is detected.

## Further reading

- [Prepare a Clean Spreadsheet for Bulk Crypto Postage](https://telegra.ph/Prepare-a-Clean-Spreadsheet-for-Bulk-Crypto-Postage-11-11)
- [btcpostage alternative: how should you reconcile crypto postage at month-end?](https://bitcoinshippinglabels.ghost.io/btcpostage-alternative-how-should-you-reconcile-crypto-postage-at-month-end/)

---

*Originally published on [Bitcoin Shipping Labels](https://www.bitcoinshippinglabels.com) - Pay for shipping with cryptocurrency.*
