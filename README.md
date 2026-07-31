# gxbs-studio

Commissions/studio backend for gxbs.dev: private studio gate, session
dashboard, admin panel, and PayPal checkout. Deployed independently at
`studio.gxbs.dev`. The public marketing site (`/`, `/blog`, `/gallery`,
`/projects`, `/partnerships`) is a separate repo, built with
[Steno](https://github.com/stenodevs/steno).

## Tech Stack

- Astro 6, Node adapter (`@astrojs/node`) in `standalone` mode — needs a
  persistent Node process, not static hosting
- Svelte 5 (`@astrojs/svelte`)
- Tailwind CSS 4
- PocketBase (`https://cdn.gxbs.dev`) as the backing database
- Resend for transactional email, PayPal for payment capture

## Requirements

- Node.js `>=22.12.0`
- pnpm

## Quick Start

```bash
pnpm install
pnpm dev
```

Then open `http://localhost:4321`.

## Scripts

- `pnpm dev` — local dev server
- `pnpm build` — production build (`dist/`)
- `pnpm start` — run the built server (`HOST=0.0.0.0 node ./dist/server/entry.mjs`)

## Routes

- `src/pages/studio/index.astro` — access gate
- `src/pages/studio/[session].astro` — session-based dashboard (`prerender = false`)
- `src/pages/studio/admin.astro`, `admin/login.astro` — authenticated admin panel
- `src/pages/api/studio/**` — commissions CRUD, auth (signed cookie via `src/middleware.ts`)
- `src/pages/api/paypal/**` — order create/capture

## Environment Variables

```bash
cat > .env <<'EOF'
STUDIO_ADMIN_USERNAME=owner
STUDIO_ADMIN_PASSWORD=change_me
STUDIO_AUTH_SECRET=replace_with_a_long_random_secret
STUDIO_KOFI_URL=https://ko-fi.com/gabs
STUDIO_GITHUB_SPONSORS_URL=https://github.com/sponsors/gabs
RESEND_API_KEY=re_xxxxxxxxxxxxxxxxx
STUDIO_EMAIL_FROM="gxbs Studio <studio@your-domain.com>"
STUDIO_EMAIL_REPLY_TO=hello@your-domain.com
PAYPAL_CLIENT_ID=
PAYPAL_CLIENT_SECRET=
PAYPAL_ENV=sandbox
EOF
```

`STUDIO_AUTH_SECRET` signs the admin session cookie. `STUDIO_KOFI_URL` /
`STUDIO_GITHUB_SPONSORS_URL` back the admin payment-link action.
`RESEND_API_KEY` + `STUDIO_EMAIL_FROM` (verified sender) drive lifecycle
emails from `src/utils/studioEmailTemplates.ts`. `PAYPAL_*` back
`src/utils/paypalServer.ts` and the `/api/paypal/*` routes.

The PocketBase URL (`https://cdn.gxbs.dev`) is hardcoded in
`src/lib/pocketbase.ts`, not read from env.

## Deployment

Runs as a standalone Node server behind a reverse proxy, on the same VPS as
the Steno site, bound to `studio.gxbs.dev`:

1. `pnpm install && pnpm build`
2. Run `node dist/server/entry.mjs` (e.g. under systemd/pm2), pick an internal
   port
3. Point the `studio.gxbs.dev` reverse-proxy server block at that port
4. Add a DNS record for `studio.gxbs.dev` → the VPS
