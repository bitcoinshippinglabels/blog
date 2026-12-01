---
title: "Validate Canadian Postal Codes in a Sheet Before Bitcoin Postage"
date: 2026-12-01
excerpt: ""
keywords: ["bitcoin postage"]
category: "crypto-shipping"
author: "Bitcoin Shipping Labels"
---

A bad postal code is one of the cheapest mistakes to catch before you buy bitcoin postage for a Canadian order. Buyers type `m5v3l9`, `M5V-3L9`, `M5V 3L 9`, or `M5V 3LO` with a letter O where a zero belongs. Fix these in the spreadsheet, before the address goes into a label at [www.bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com).

## The format you're checking against

Canadian postal codes follow `A1A 1A1`: letter, digit, letter, space, digit, letter, digit. The letters `DFIOQU` are never used, and W and Z don't appear as the first letter. That rule rejects a lot of typos, because the usual letter-for-digit swaps, like O for zero, land on letters that can't appear.

## Three columns in Google Sheets

Say the raw code is in column A.

**B: strip and uppercase**

```
=UPPER(REGEXREPLACE(TRIM(A2), "[^A-Za-z0-9]", ""))
```

This removes spaces, dashes and stray periods, then uppercases what's left. `m5v-3l9` becomes `M5V3L9`.

**C: put the space back**

```
=IF(LEN(B2)=6, LEFT(B2,3) & " " & RIGHT(B2,3), B2)
```

Anything that isn't six characters passes through unchanged so the next column flags it.

**D: validate**

```
=IF(REGEXMATCH(C2, "^[ABCEGHJ-NPRSTVXY][0-9][ABCEGHJ-NPRSTV-Z] [0-9][ABCEGHJ-NPRSTV-Z][0-9]$"), "OK", "CHECK")
```

Add conditional formatting so `CHECK` rows turn red. Filter on that column before you pay for any bitcoin postage.

## What the flags usually mean

| Raw input | Likely cause |
|---|---|
| `M5V 3LO` | Letter O typed for zero |
| `K1A OB1` | Same, middle position |
| `H2X1Y` | Missing a character |
| `90210` | US ZIP pasted into the wrong field |

Don't auto-correct these. A regex can tell you `3LO` is wrong. It can't tell you whether the buyer meant `3L0` or mistyped something else, so message the buyer. And an `OK` only means the format is valid. A code can match the pattern and still not exist, or belong to a different street. For anything that looks off, check the full address against an official postal code lookup.

## Then buy the label

Once every row reads `OK`, copy the cleaned column C into your addresses, not the raw column A. Open the [Ship Now label page](https://www.bitcoinshippinglabels.com/shipping), enter both addresses with the packed weight and box dimensions, and compare Canada Post against the other carriers listed. Pay in BTC, LTC, XMR, USDT or any of the 100+ supported coins, and the PDF label shows up once the payment is detected. For international parcels, customs info is entered at checkout.

For bigger batches, run the same cleanup before bulk upload. It catches formatting errors early, though it won't confirm a code matches the address or guarantee delivery. Get a quote at [https://www.bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com).

## More on this

- [Canadian Shipping Simplified: Use Bitcoin for Canada Post Labels](https://telegra.ph/Canadian-Shipping-Simplified-Use-Bitcoin-for-Canada-Post-Labels-03-10)
- [DHL bitcoin shipping: How to send a size exchange before the return arrives](https://bitcoinshippinglabels59032c24e9-cvdjg.wordpress.com/2026/10/31/dhl-bitcoin-shipping-how-to-send-a-size-exchange-before-the-return-arrives/)

---

*Originally published on [Bitcoin Shipping Labels](https://www.bitcoinshippinglabels.com) - Pay for shipping with cryptocurrency.*
