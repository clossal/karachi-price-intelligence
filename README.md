# Karachi Price Intelligence: Reading Urdu Price Sheets

A correctly recognized number can still be the wrong price if it lands in the next market’s column. I used the ruled lines on an Urdu price list to keep the text anchored to the physical table.

![Ruled table geometry over the sanitized Karachi vegetable price list](vegetable-price-list-geometry.webp)

## Check one price yourself

Open the [interactive evidence viewer](https://clossal.dev/karachi-price-intelligence/demo/), pick a commodity and inspect the source cell. The September 17, 2026 sheet retains 24 physical rows and 48 commodity slots, with 129 verified price values and 15 missing values. A missing value stays visible as a gap.

![Sanitized September 17 source sheet with the original ruled price columns](vegetable-price-list-sanitized.webp)

The overlay above follows the same ruled rows you can see in this scan. In the viewer, try a missing price as well as a filled one: both still have a place on the page.

## How the record was checked

Whole-document Google Vision OCR supplied cached text. Local PaddleOCR and ruled-table geometry located the rows and columns. I assigned words by position and compared the physical row count with the recognized body rows. Review, import and publication have separate approvals. The saved cell boundaries let you inspect word placement; they do not independently benchmark line detection.

This repository presents a sanitized example and links to the running demonstration. It does not include the OCR backend, raw responses, original contact details or a market forecast. [Walk through the case](https://clossal.dev/case-study-karachi-price-intelligence).
