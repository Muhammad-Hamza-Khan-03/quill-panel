# Contributing to Quill Panel

Thanks for contributing to Quill Panel.

This repository is the admin-facing operational panel for catalogue, category, media, and inventory workflows. Changes here can affect publishing workflows, internal tooling, and backend integration behavior.

## Principles

- keep admin workflows reliable
- optimize for maintainability and clarity
- document integration assumptions
- avoid silently changing API contracts
- never commit real secrets or production-only values

## Before you start

1. Sync with the latest `main`
2. Read `README.md`
3. Review `package.json` scripts
4. Review the backend integration notes if changing auth or API behavior

## Local setup

Create a local env file:

```bash
cp .env.example .env.local
npm ci
npm run dev
```

## Recommended environment variables

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
NEXT_PUBLIC_ADMIN_KEY=replace-with-dev-only-key
NEXT_PUBLIC_STOREFRONT_URL=http://localhost:3000
```

## Validation checklist

```bash
npm ci
npm run lint
npm run build
```

If you change critical admin flows, also manually verify:
- login/access flow
- inventory listing
- add/edit inventory
- category workflows
- media workflow
- storefront preview links

## Contribution workflow

1. Create a focused branch
2. Make one coherent change at a time
3. Update docs when setup, env, or API behavior changes
4. Run lint/build before submitting
5. Include UI screenshots for admin changes when useful

## Commit style

Use clear conventional-style commit prefixes where possible:
- `feat:` new admin functionality
- `fix:` bug fixes
- `docs:` documentation updates
- `refactor:` structure-only changes
- `test:` tests added or updated
- `chore:` maintenance work

## Pull request expectations

A strong PR should include:
- summary of the change
- why it was needed
- affected admin areas
- test/verification notes
- env or deployment changes
- API contract changes, if any

## Documentation expectations

Update docs when you change:
- setup steps
- environment variables
- backend route expectations
- authentication behavior
- deployment behavior

At minimum, review whether these files need updates:
- `README.md`
- `.env.example`
- any deployment notes you add later

## Security rules

- never commit real admin secrets
- avoid exposing long-lived admin credentials in examples beyond dummy placeholders
- be careful with browser-delivered config
- document security implications when changing auth or API access patterns

## If your change affects backend integration

Document clearly:
- expected route paths
- required headers
- request format
- whether uploads use JSON or multipart
- whether auth assumptions changed

## Questions before merging

- Is setup still accurate for a new developer?
- Are env vars documented?
- Is backend integration behavior still clearly described?
- Does this introduce any browser-side secret exposure risk?
