---
title: "Bitcoin Cash or Bitcoin? Avoid Chain Mix-Ups With Bitcoin Postage"
date: 2026-12-02
excerpt: ""
keywords: ["bitcoin postage"]
category: "crypto-shipping"
author: "Bitcoin Shipping Labels"
---

If you hold both BTC and BCH, paying for bitcoin postage has one easy trap. The two tickers sit right next to each other in most wallets and exchange withdrawal menus. Pick the wrong one and the payment won't match the order.

## Why the coin has to match

At checkout on [bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com), you choose a coin after picking a carrier service. NOWPayments, the payment processor, then shows a unique payment address and an exact amount for that asset. A BTC invoice watches the Bitcoin chain. A BCH invoice watches the Bitcoin Cash chain. They've been separate networks since the 2017 fork, so coins sent on one won't show up on the other.

Addresses are where people slip. Common BCH CashAddr addresses start with `q` or `p`, sometimes with a `bitcoincash:` prefix, and those are easy to spot. Some wallets and exchanges still display legacy BCH addresses starting with `1` or `3`. Older BTC addresses use the same prefixes, and a wallet may accept the paste without complaint. Recovering a wrong-chain send is slow at best and sometimes impossible.

## Pre-send check

```
coin:    invoice ticker == ticker on your send screen (BTC vs BCH)
network: exchange withdrawal network == native chain of the invoice
address: full destination address == full checkout address
amount:  amount that ARRIVES >= exact invoice amount
```

1. **Coin.** Read the ticker on the send screen and ignore the logo. BTC and BCH icons look alike in plenty of apps.
2. **Network.** Some exchanges list several networks for one asset, including wrapped versions. Pick the native chain you chose at checkout.
3. **Address.** Compare the whole destination address against the checkout page. A substituted address can share the first and last characters. Scanning the QR code still means checking what your wallet filled in.
4. **Amount.** Some exchanges subtract their withdrawal fee from the number you type, which leaves the invoice short. Add that fee so the full amount lands. Your wallet's network fee is paid on top and goes to the network, not to us.

Copy the recovery link under the QR code before you send. It gets you back to the order if you close the tab. Once payment is detected, the PDF label appears for download, usually within a few minutes. Bitcoin can take longer when the network is busy.

Still comparing coins for bitcoin postage? The breakdown of [Bitcoin vs Ethereum for shipping labels](https://www.bitcoinshippinglabels.com/blog/bitcoin-vs-ethereum-for-shipping-which-is-better) covers how the two differ at checkout.

Pick your coin, run the four checks and send. Buy postage at [www.bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com).

## More on this

- [Can Book Sellers Include Promotional Inserts When They Buy Postage With Bitcoin?](https://bitcoinshippinglabels.ghost.io/can-book-sellers-include-promotional-inserts-when-they-buy-postage-with-bitcoin/)
- [Step-by-Step: How to Buy Your First Shipping Label with Bitcoin](https://write.as/co275mh2qyolft6q)

---

*Originally published on [Bitcoin Shipping Labels](https://www.bitcoinshippinglabels.com) - Pay for shipping with cryptocurrency.*
