# Running this as a SaaS

Set `MUAPI_SERVER_KEY` and the app switches from "bring your own key" to a multi-user SaaS:

- `/` landing page, `/signup`, `/login`, `/account` (credits + top-up), `/studio` (the original studio, behind login)
- `/admin` (admins only): edit brand name/logo/colour, landing copy, credit pricing per model, credit packs, which studios are visible, sign-ups, and manage users (grant credits, disable, promote)
- Your MuAPI key stays on the server. Browsers only hold a signed session cookie; every proxy route requires it.
- Every generation costs credits (rules in Admin -> Pricing). Failed upstream calls on `/api/v1/*` are refunded.

## Deploy in one click

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fmentorslebanon-web%2Fmy-ai-studio&env=MUAPI_SERVER_KEY%2CSESSION_SECRET%2CADMIN_EMAILS&envDescription=MUAPI_SERVER_KEY+%3D+your+MuAPI+key+%28turns+SaaS+mode+on%29.+SESSION_SECRET+%3D+any+long+random+string.+ADMIN_EMAILS+%3D+your+email+%28gets+%2Fadmin%29.&envLink=https%3A%2F%2Fgithub.com%2Fmentorslebanon-web%2Fmy-ai-studio%2Fblob%2Fmain%2FSAAS.md&project-name=my-ai-studio&repository-name=my-ai-studio&stores=%5B%7B%22type%22%3A%22integration%22%2C%22protocol%22%3A%22storage%22%2C%22productSlug%22%3A%22upstash-kv%22%2C%22integrationSlug%22%3A%22upstash%22%7D%5D)

1. Push this folder to your own GitHub repo (`git init && git add . && git commit -m init && git push`).
2. Create the repo as `mentorslebanon-web/my-ai-studio` (the button already points there; if you name it differently, edit the URL).
3. Click the button, fill the three variables, and accept the Upstash Redis store so accounts persist.
4. Open the site, sign up with your `ADMIN_EMAILS` address, then visit `/admin`.

## Setup
1. `cp .env.example .env.local` and fill it in. Put your email in `ADMIN_EMAILS`.
2. `git submodule update --init --recursive && npm install && npm run build:packages`
3. `npm run dev`, sign up with your admin email, open `/admin`.

## Deploying on Vercel
Add the env vars in the project settings **and a Redis store** (Upstash from the Vercel marketplace): the local file store is wiped on serverless hosts.

## Known limits (be honest with yourself before launch)
- Users are one JSON document and credit changes are read-modify-write: fine for a launch, not for heavy concurrency. Swap `lib/saas/store.js` / `auth.js` for Postgres when you grow.
- Only generation POSTs are metered (`lib/saas/guard.js`, `meteredEndpoint`). Workflow runs and agent chats are metered by name pattern; check real MuAPI endpoint names against your bill and adjust.
- No email verification or password reset yet.
- Refunds only happen on the generic `/api/v1/*` route.

## Notes on this bundle
- The three git submodules (Vibe-Workflow, Open-Poe-AI, Open-AI-Design-Agent) were empty in the zip you uploaded, so I fetched their current `main` and included them. `vercel.json` builds the packages before `next build`.
- Tested: build, signup/login, forged-cookie rejection, credit charge, refund on upstream failure, 402 when out of credits, admin-only routes, live brand edit. NOT tested: real MuAPI generations (needs your key), Stripe checkout/webhook (needs your Stripe account).
