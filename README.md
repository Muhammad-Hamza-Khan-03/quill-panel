# Quill Panel

[![Main Branch](https://img.shields.io/badge/branch-main-111827?style=flat-square)](https://github.com/Muhammad-Hamza-Khan-03/quill-panel/tree/main)
[![Framework](https://img.shields.io/badge/framework-Next.js_16-000000?style=flat-square&logo=next.js)](./package.json)
[![Language](https://img.shields.io/badge/language-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](./src)
[![Runtime](https://img.shields.io/badge/runtime-React_19-149ECA?style=flat-square&logo=react&logoColor=white)](./src)
[![Deployment](https://img.shields.io/badge/deploy-Cloudflare_OpenNext-F38020?style=flat-square&logo=cloudflare&logoColor=white)](./package.json)
[![Admin UI](https://img.shields.io/badge/surface-Admin_Panel-6D28D9?style=flat-square)](./src/app/admin)

Administrative control panel for managing a luxury fashion catalogue and related operations.

Quill Panel is a Next.js-based admin interface for inventory management, category management, media workflows, scraping-trigger workflows, and storefront preview links. It is designed as the operational dashboard side of the commerce stack.

## At a glance

- *Purpose:* admin-facing operational panel for product and catalogue workflows
- *Framework:* Next.js + React + TypeScript
- *Operational areas:* inventory, categories, media, scraper, dashboard
- *Deployment path:* OpenNext on Cloudflare
- *Integration model:* browser-based admin UI talking to backend APIs

## Quick links

- [What the app does](#what-the-app-does)
- [Local development setup](#local-development-setup)
- [How authentication currently works](#how-authentication-currently-works)
- [Backend integration notes](#backend-integration-notes)
- [Deployment](#deployment)
- [Contributing](./CONTRIBUTING.md)

## Why this repo exists

Customer storefronts need a separate operational surface for catalogue changes, publishing workflows, inventory updates, and internal content tasks. This repository provides that surface.

This README is written for:
- developers onboarding to the admin codebase
- operators deploying the admin panel
- collaborators who need to understand environment requirements quickly
- maintainers validating how the panel talks to its backend APIs

## What the app does

Based on the current codebase, Quill Panel includes:
- admin login via access key flow
- inventory listing
- add/edit inventory flows
- category management
- media upload workflow
- scraper workflow triggers
- storefront preview links for products and collections
- dashboard overview with product/category/status widgets

## Tech stack

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- Framer Motion
- Axios
- Zustand
- OpenNext Cloudflare tooling
- Wrangler

## Repository structure

```text
quill-panel/
├── public/
├── src/
│   ├── app/
│   │   ├── page.tsx
│   │   └── admin/
│   │       ├── page.tsx
│   │       ├── inventory/
│   │       ├── categories/
│   │       ├── media/
│   │       └── scraper/
│   ├── components/
│   ├── context/
│   ├── lib/
│   └── store/
├── next.config.ts
├── package.json
└── README.md
```

## Scripts

```bash
npm run dev       # local development
npm run build     # production build
npm run start     # serve production build locally
npm run lint      # lint the project
npm run preview   # build and preview using OpenNext Cloudflare
npm run deploy    # deploy using OpenNext Cloudflare
npm run upload    # upload build using OpenNext Cloudflare
npm run cf-typegen
```

## Prerequisites

- Node.js 20+ (Node 22 recommended for consistency with modern Next.js tooling)
- npm
- access to the target backend API
- Cloudflare account/tooling if using the OpenNext deployment flow

## Local development setup

### 1) Clone the repository

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/quill-panel.git
cd quill-panel
```

### 2) Install dependencies

```bash
npm ci
```

### 3) Configure environment variables

There is no committed `.env.example` file in the inspected repository, so create a local `.env.local` manually.

Recommended minimum local configuration:

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
NEXT_PUBLIC_ADMIN_KEY=replace-with-dev-only-key
NEXT_PUBLIC_STOREFRONT_URL=http://localhost:3000
```

### Environment variables used in the current code

| Variable | Purpose | Where it is used |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | Base URL for backend API requests | shared API client and auth flow |
| `NEXT_PUBLIC_ADMIN_KEY` | Admin key attached to API requests in the browser client | `src/lib/api.ts` |
| `NEXT_PUBLIC_STOREFRONT_URL` | Storefront preview link base | inventory/category preview actions |

### 4) Start the dev server

```bash
npm run dev
```

Default app URL:
- `http://localhost:3000`

## How authentication currently works

The current implementation:
- renders a login screen at the root route
- submits the entered access key to `${NEXT_PUBLIC_API_URL}/admin/verify-key`
- stores auth state in browser cookies
- stores the entered admin key in a browser cookie
- also configures the shared Axios client to send `x-admin-key` from `NEXT_PUBLIC_ADMIN_KEY`

This is important context for deployment and security review.

## Backend integration notes

The current source code expects backend routes such as:
- `/admin/verify-key`
- `/admin/products`
- `/admin/categories`
- `/admin/scrape`
- `/admin/scraped-products`
- `/uploads/image`

It also currently sends multipart payloads in some flows, including `product_data` and media uploads.

If you connect this panel to a different backend, validate:
- route paths
- authentication model
- request body shape
- upload behavior
- publish/archive/status update endpoints
- inventory update semantics

## Production hardening note

The current code references `NEXT_PUBLIC_ADMIN_KEY`, which means the key is intended to be available to browser-delivered code. That can be acceptable for isolated internal tools in tightly controlled environments, but it is not the strongest production security posture for a public internet deployment.

For hardened production use, prefer:
- server-side secret handling
- short-lived authenticated admin sessions
- a trusted proxy or BFF layer for write operations
- no long-lived admin secret exposed in browser source or client-side env

If this panel is being paired with a production commerce API, validate the security and route contract before launch.

## Build and verification

Run the standard checks:

```bash
npm ci
npm run lint
npm run build
```

If using Cloudflare/OpenNext:

```bash
npm run preview
npm run deploy
```

## Deployment

The repository is set up for Cloudflare-oriented deployment via OpenNext:
- `npm run preview`
- `npm run deploy`
- `npm run upload`

Before deploying, make sure:
- all required env vars are configured
- the backend API is reachable from the deployed panel
- the admin authentication flow is valid for the target environment
- storefront preview URLs point to the correct public storefront origin

## Representative app areas

### Login / access
- `src/app/page.tsx`
- `src/context/AuthContext.tsx`

### Dashboard
- `src/app/admin/page.tsx`

### Inventory
- `src/app/admin/inventory/`

### Categories
- `src/app/admin/categories/`

### Media
- `src/app/admin/media/`

### Scraper
- `src/app/admin/scraper/`

## Recommended onboarding order

If you are new to the repo, read in this order:
1. this `README.md`
2. `package.json`
3. `src/lib/api.ts`
4. `src/context/AuthContext.tsx`
5. `src/app/admin/page.tsx`
6. `src/store/`

## Suggested next improvement for the repo itself

A strong next improvement would be to add a committed `.env.example` that documents:
- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_ADMIN_KEY`
- `NEXT_PUBLIC_STOREFRONT_URL`

That would make onboarding and deployment significantly easier.

## License / ownership

No license is declared in the inspected repository files at the time of writing. Add one explicitly if you plan to open-source or redistribute the code.
