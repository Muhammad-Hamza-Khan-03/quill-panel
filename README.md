# Quill Panel: Next.js 16 Admin Dashboard for an E-commerce Catalogue (Inventory, Categories, Media, Scraper)

Quill Panel is the admin dashboard for Quill, a three-part e-commerce experiment for a pashmina shawl shop. Built with Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Zustand, it lets staff manage products and categories, upload images to Cloudinary, run the product scraper and import scraped products. It talks to the [quill-store](https://github.com/Muhammad-Hamza-Khan-03/quill-store) FastAPI backend and has OpenNext scripts for deploying to Cloudflare Workers.

**Topics:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Zustand, Axios, Framer Motion, admin dashboard, CMS, inventory management, product catalogue, Next.js middleware, OpenNext, Cloudflare Workers, Wrangler, REST API client, e-commerce admin panel.

The Quill project has three repositories:

| Repo | Role |
|---|---|
| [quill-web](https://github.com/Muhammad-Hamza-Khan-03/quill-web) | Customer storefront (Next.js 14) |
| **quill-panel** (this repo) | Admin panel (Next.js 16) |
| [quill-store](https://github.com/Muhammad-Hamza-Khan-03/quill-store) | REST API, cache and scraper (FastAPI, MongoDB, Redis) |

## What it does

| Page | What staff can do |
|---|---|
| `/` | Sign in with an access key |
| `/admin` | Overview: product, category and status counts |
| `/admin/inventory` | List, search, change status, delete products; open a storefront preview |
| `/admin/inventory/add`, `/admin/inventory/edit/[id]` | Create and edit products with images and colour variations |
| `/admin/categories` | Create, edit and delete categories |
| `/admin/media` | Upload images to Cloudinary through the API |
| `/admin/scraper` | Start the scraper and page through scraped products to import |

## Architecture

```mermaid
flowchart LR
    U[Staff browser] --> MW[Next.js middleware<br/>checks admin_auth cookie]
    MW --> UI[Admin pages<br/>React 19 + Tailwind 4]
    UI --> ST[Zustand stores<br/>products, categories, scraper]
    ST --> AX[Axios client<br/>x-admin-key header]
    AX --> API[quill-store FastAPI<br/>/api/v1/admin/...]
    API --> DB[(MongoDB)]
    API --> CL[Cloudinary]
    UI -.preview links.-> WEB[quill-web storefront]
```

Each admin area has one Zustand store (`src/store/`) that owns its data, loading state and API calls, so pages stay thin.

## Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, React Compiler |
| Language and styling | TypeScript, Tailwind CSS 4 |
| State and data | Zustand, Axios |
| UI | Framer Motion, lucide-react, react-hot-toast |
| Deployment | OpenNext for Cloudflare, Wrangler |

## Run locally

Requirements: Node.js 20 or later, and a running [quill-store](https://github.com/Muhammad-Hamza-Khan-03/quill-store) API.

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/quill-panel.git
cd quill-panel
npm ci
cp .env.example .env.local
npm run dev
```

| Variable | Purpose |
|---|---|
| `NEXT_PUBLIC_API_URL` | API base, for example `http://localhost:8000/api/v1` |
| `NEXT_PUBLIC_ADMIN_KEY` | Key sent as `x-admin-key` (see Known issues) |
| `NEXT_PUBLIC_STOREFRONT_URL` | Storefront origin for preview links |

Other scripts: `npm run lint`, `npm run build`, `npm run preview` (OpenNext build and local Workers preview), `npm run deploy` (Cloudflare).

## Known issues

This panel is a prototype. The issues below are common in quick admin panels, and the fixes apply to most Next.js projects:

- **The admin key ships to the browser.** Any `NEXT_PUBLIC_` variable is bundled into client JavaScript, so `NEXT_PUBLIC_ADMIN_KEY` is readable by anyone who loads the panel. Fix: keep the key on the server and call the API from Next.js route handlers or server actions.
- **The login cookie can be forged.** The middleware only checks that the `admin_auth` cookie equals `"true"`, and the browser sets that cookie itself. Fix: have the server issue an HttpOnly session cookie and check it on every request.
- **The entered key is stored in a plain cookie** (`admin_key`) and is not used for API calls.
- `@google/genai` is installed but not used.
- No tests.

[Elegance Shawls](https://github.com/Muhammad-Hamza-Khan-03/Elegance-Shawls) is the later project that fixes these points: individual admin accounts, server-side sessions, a Next.js proxy for admin calls and an audit log.

## Project layout

```text
src/
  app/
    page.tsx              Sign-in
    admin/                Dashboard, inventory (list, add, edit), categories, media, scraper
  components/             Sidebar, skeletons, providers, effects
  context/AuthContext.tsx Sign-in state
  store/                  Zustand stores: products, categories, scraper
  lib/api.ts              Axios client
  middleware.ts           Guards /admin/* routes
```

## What this project shows

- Front-end development with Next.js 16, React 19 and TypeScript.
- State management with Zustand and a typed REST client.
- Admin dashboard and CMS features: CRUD forms, image upload, data import.
- Edge deployment setup with OpenNext and Cloudflare Workers.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
