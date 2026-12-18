# Quill Web: Next.js 14 Luxury Fashion Storefront (Product Catalogue, Reviews, Cart) for a FastAPI Backend

Quill Web is the customer storefront for Quill, a three-part e-commerce experiment for a pashmina shawl shop. It is a Next.js 14 App Router site in TypeScript with Tailwind CSS, Framer Motion and Zustand. Shoppers browse collections and categories, open product pages with colour variations, read and write reviews, share products and build a cart. Data comes from the [quill-store](https://github.com/Muhammad-Hamza-Khan-03/quill-store) FastAPI API, and images are served from Cloudinary through `next/image`.

**Topics:** Next.js 14, React 18, TypeScript, Tailwind CSS, Framer Motion, Zustand, Axios, App Router, dynamic routes, next/image, Cloudinary, e-commerce storefront, product catalogue, product reviews, shopping cart, luxury fashion website, dark theme UI, responsive design.

The Quill project has three repositories:

| Repo | Role |
|---|---|
| **quill-web** (this repo) | Customer storefront (Next.js 14) |
| [quill-panel](https://github.com/Muhammad-Hamza-Khan-03/quill-panel) | Admin panel (Next.js 16) |
| [quill-store](https://github.com/Muhammad-Hamza-Khan-03/quill-store) | REST API, cache and scraper (FastAPI, MongoDB, Redis) |

## What it does

| Route | Page |
|---|---|
| `/` | Home page |
| `/collections` | All collections |
| `/collection/[slug]`, `/category/[slug]` | Products in a collection or category |
| `/product/[slug]` | Product page: images, price, colour variations, reviews, share (WhatsApp and others), add to cart |
| `/cart` | Cart with quantities and PKR total |
| `/about`, `/heritage` | Brand pages |
| `/ai` | Placeholder for a planned AI stylist ("coming soon") |

## Architecture

```mermaid
flowchart LR
    U[Shopper browser] --> N[Next.js 14 App Router<br/>pages + pages_components]
    N --> Z[Zustand stores<br/>products, categories, reviews]
    N --> CART[CartProvider<br/>React context]
    Z --> AX[Axios client]
    AX -->|GET /products, /categories<br/>GET/POST /reviews| API[quill-store FastAPI]
    API --> R[(Redis cache)]
    API --> M[(MongoDB)]
    N -->|next/image| CDN[Cloudinary and<br/>allow-listed image hosts]
```

Route files in `app/` stay small and render screens from `pages_components/`. Data fetching lives in the Zustand stores, so screens only read state and call actions.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js 14 (App Router), React 18 |
| Language and styling | TypeScript, Tailwind CSS 3, Playfair Display and Inter fonts |
| State and data | Zustand, React context (cart), Axios |
| UI | Framer Motion, lucide-react, Tabler icons, react-hot-toast |
| Images | `next/image` with remote patterns, Cloudinary, `sharp` |

The visual direction (dark editorial theme, typography, planned scroll-driven image sequence) is written up in [`design.md`](./design.md).

## Run locally

Requirements: Node.js 18 or later and a running [quill-store](https://github.com/Muhammad-Hamza-Khan-03/quill-store) API.

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/quill-web.git
cd quill-web
npm ci
echo "NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1" > .env.local
npm run dev          # http://localhost:5000
```

Optional: `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME` for Cloudinary image URLs. `scripts/upload-to-cloudinary.mjs` uploads the frames in `public/sequence/` and writes `data/cloudinary-manifest.json` (needs the `CLOUDINARY_*` keys in `.env.local`).

## Limits

- **No checkout.** The "Proceed to Checkout" button has no handler yet.
- **The cart is not saved.** It lives in React state, so a page reload empties it. A Zustand `persist` store or `localStorage` would fix this.
- **The scroll animation is not wired up.** `public/sequence/` and `public/sequence2/` hold 240 frames each and the Cloudinary manifest exists, but no component draws them yet.
- The AI stylist page is a placeholder; `@google/genai` is installed and the logo service using it is commented out.
- No tests.

## Project layout

```text
app/                 Routes (App Router): home, collections, collection, category, product, cart, about, heritage, ai
pages_components/    Full-page screens used by the routes
components/          Navbar, footer, product card, cart provider, review and share modals
store/               Zustand stores: products, categories, reviews
lib/                 Axios client, Cloudinary helpers, formatters
scripts/             Cloudinary batch upload
public/sequence*/    Image frames for the planned scroll animation
design.md            Design system notes
```

## What this project shows

- Front-end development with Next.js, React and TypeScript.
- E-commerce UI: catalogue browsing, product pages, reviews, cart.
- State management with Zustand and React context, and a REST API client.
- Image delivery with `next/image` and Cloudinary.
- UI and motion design with Tailwind CSS and Framer Motion.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
