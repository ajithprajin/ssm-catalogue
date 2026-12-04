# SSM Enterprises Catalogue

A mobile-friendly online product catalogue for **Sri Sevvel Murugan Enterprises**, a small shop selling showcase pieces, wall hangings, devotional items, stationery and groceries. Customers browse the products and place orders over WhatsApp.

It's a static site with no build step and no backend.

## Features

- **Live product data:** products are read from a Google Sheet when the page loads, so the shop updates the catalogue by editing the sheet and doesn't need to touch the code.
- **Browse and filter:** category buttons, tag filters with counts, and price sorting (low to high, high to low).
- **Product detail view:** tap a product for a full view with the browser back button supported.
- **WhatsApp ordering:** each "Order" button opens WhatsApp with a pre-filled message naming the product.
- **Contact page:** `contactus.html` sends a free-text query to the shop over WhatsApp, for bulk and party orders.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The catalogue: layout, styles and all the logic |
| `contactus.html` | Contact and bulk-order page |

## How the data works

`index.html` fetches the sheet through Google's `gviz` JSON endpoint. Each row is one product with these columns, in order:

1. Name
2. Category
3. Tags (comma-separated)
4. Details
5. Quantity in stock
6. Price (₹)
7. Image URL

The sheet has to be viewable by anyone with the link for the page to load it. To point the site at a different sheet, change `sheetID` in `index.html`.

## Run locally

Open `index.html` in a browser. You need to be online for the sheet, product images and decorative images to load.

## Hosting

Served with GitHub Pages from the `main` branch: https://ajithprajin.github.io/ssm-catalogue/

## What was done in this repo

This project used to live in my GitHub profile repo (`ajithprajin/ajithprajin`), mixed in with my profile. I moved it into its own repo and left the original history there.

- Moved `index.html` and `contactus.html` into this repo with no functional changes.
- Removed the `CNAME` file, so the site no longer uses the `sculptedbytes.com` custom domain and is served from the default GitHub Pages URL instead.
- Removed a floating "group chat" button in `index.html` whose link was an unfinished placeholder (`chat.whatsapp.com/XXXXXXXXXXX`) and went nowhere.
- Added this README.
- Turned on GitHub Pages for this repo and turned it off on the old one.
