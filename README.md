# SHOP.CO

A storefront for a small online shop. Customers browse products, view details,
and sign in through the shop's admin dashboard to access their profile.

## Features

- **Home** — hero promo, brand board, and the latest arrivals.
- **Catalog** — product grid with sorting by latest, price high-to-low, and
  price low-to-high, plus a "see more" loader for paging.
- **Product detail** — image gallery, title, price with discount, description,
  color and size pickers, and stock info.
- **Cart** — page scaffold and cart action in the header.
- **Authentication** — login starts in the dashboard and returns through a
  verification page that stores the session. Signed-in users get a profile
  page; guests see a login button.
- **Profile** — account details, role, address, and status.
- **Protected access** — `/profile` requires a session; unauthenticated visits
  are redirected home. Expired sessions are cleared automatically.

## Pages

| Route | Purpose |
| --- | --- |
| `/` | Landing page with hero and new arrivals |
| `/product` | Sortable, paginated catalog |
| `/product/[id]` | Single product details |
| `/cart` | Shopping cart |
| `/profile` | Signed-in account view |
| `/verify` | Login callback that completes sign-in |

## Project layout

- `src/app` — pages, routes, and session handling
- `src/shared/components` — reusable UI (header, hero, product cards, detail,
  footer, buttons)
- `src/shared/services` — product data fetching
- `src/shared/assets` — images and logos
- `src/types` — shared data shapes

## Status

Storefront browsing and authentication are functional. Checkout and cart
persistence are not implemented yet.
