# Amazon clone

A front-end clone of Amazon built with HTML, CSS, and JavaScript ES modules. It has no framework and no build step. Visitors browse a product grid, add items to a cart that survives page reloads, and review delivery options and totals on a checkout page.

Live demo: [alijamshidy.github.io/amazon-clone](https://alijamshidy.github.io/amazon-clone/)

![Storefront with the product grid](docs/screenshots/home.png)

## Features

- Product grid with 42 products, images, star ratings, and prices
- Quantity selector from 1 to 10 and an Added confirmation on each product
- Cart saved in `localStorage` under the key `cart`
- Checkout page with a per-item delivery date, three delivery options, and a payment summary
- Delivery options: free in 7 days, $4.99 in 3 days, and $9.99 in 1 day
- Payment summary with items, shipping, total before tax, 10% estimated tax, and order total
- Delivery dates calculated with [Day.js](https://day.js.org/)
- Orders and tracking pages as static demos

![Checkout page with delivery options and payment summary](docs/screenshots/checkout.png)

## Getting started

Serve the repository with any static file server. Browsers block ES module imports on `file://` URLs, so opening `index.html` directly shows a blank product grid.

```bash
git clone https://github.com/alijamshidy/amazon-clone.git
cd amazon-clone
python -m http.server 8000
```

Open `http://localhost:8000`. If you prefer Node.js, run `npx serve -p 8000` instead of the Python command.

The project has no package manager setup and needs no environment variables. Day.js ships in `scripts/dayjs.min.js`, and the only external request is the Roboto font from Google Fonts.

## Pages

| Page | Description |
| --- | --- |
| `index.html` | Storefront with the product grid |
| `checkout.html` | Order summary, delivery options, and payment summary |
| `orders.html` | Order history, static demo |
| `tracking.html` | Shipment tracking with a progress bar, static demo |

## Project structure

```text
data/        products, cart state with localStorage, delivery options
scripts/     storefront logic, checkout rendering, money formatting, Day.js
styles/      shared and per-page stylesheets
images/      product, icon, and rating images
docs/        README screenshots
```

`backend/products.json` is a copy of the product data that the pages do not load.

## Deployment

The workflow in [`.github/workflows/static.yml`](.github/workflows/static.yml) publishes the repository to GitHub Pages on every push to `main`.

## Known limitations

This is a learning project, so several controls are visual only:

- The search bar has no event handler
- Product cards do not link to a detail page
- Place your order does not create an order
- The cart badge on `orders.html` and `tracking.html` is hardcoded
- The project has no authentication and no backend
