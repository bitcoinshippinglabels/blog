---
title: "Bitcoinpostage Print Batching: Merge Single-Label PDFs Into One Job"
date: 2026-12-12
excerpt: ""
keywords: ["bitcoinpostage"]
category: "crypto-shipping"
author: "Bitcoin Shipping Labels"
---

If your December bitcoinpostage routine is "download a PDF, print, download the next, print," you're paying for it in printer wake-ups and stray labels stuck in the tray. Every label from the [Bitcoin Shipping Labels site](https://www.bitcoinshippinglabels.com) is a standard 4x6 PDF, so you can merge a night's orders into one file and send a single print job.

## Merge the files

Keep source labels and merged output in separate folders. If you rerun a merge in the same folder, a glob like `*.pdf` will pick up yesterday's `batch.pdf` and duplicate every label in it. Name the sources with a zero-padded prefix (`001-`, `002-`) so the glob sorts them in order:

```sh
cd ~/labels-dec
mkdir -p out

# qpdf
qpdf --empty --pages labels/*.pdf -- out/batch.pdf

# poppler-utils
pdfunite labels/*.pdf out/batch.pdf
```

Prefer a GUI? On macOS, open the first label in Preview, show thumbnails and drag the rest in below it. Most desktop PDF editors on Windows and Linux have a "combine files" option.

## Print at the right size

**Thermal stock (4x6):** Set the driver's paper size to 4x6 and print at "actual size." "Fit to page" can resize the label, smaller or larger, and a resized barcode may not scan. Check the first printed label against the PDF before running the rest.

**Plain 8.5x11 paper:** A thermal printer isn't required. Two labels per sheet:

```sh
pdfjam --nup 2x1 --papersize '{8.5in,11in}' \
  --noautoscale true --frame true out/batch.pdf -o out/batch-2up.pdf
```

`--frame true` draws a cut line around each label. Two 4x6 labels side by side leave very little room at the edges, so some printers will clip them. Print at actual size and confirm both labels and both barcodes are complete before you cut. Trim on the line and tape every edge flat, keeping tape off the barcode.

## Count before you tape

```sh
qpdf --show-npages out/batch.pdf
# or
pdfinfo out/batch.pdf | grep Pages
```

The page count should match the night's order list. On the 2-up file, expect half that many sheets, rounded up. A short count is easy to fix at the desk. A mislabeled parcel that's already left is much harder.

Missing a PDF from your downloads folder? Recover it with the order ID or the email you used. The [shipping label FAQ](https://www.bitcoinshippinglabels.com/faq) has the details. A free account also keeps label history, which makes it easy to compare the printed stack against what you actually bought with bitcoin postage.

Ship now: buy the batch at [https://www.bitcoinshippinglabels.com](https://www.bitcoinshippinglabels.com), then merge, count and print once.

## Related reading

- [Step-by-Step: How to Buy Your First Shipping Label with Crypto](https://write.as/95ctf7inb50fbl1z)
- [Step-by-Step Guide: How to Buy Your First Shipping Label with Bitcoin](https://telegra.ph/Step-by-Step-Guide-How-to-Buy-Your-First-Shipping-Label-with-Bitcoin-02-14)

---

*Originally published on [Bitcoin Shipping Labels](https://www.bitcoinshippinglabels.com) - Pay for shipping with cryptocurrency.*
