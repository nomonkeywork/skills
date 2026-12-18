---
name: payload-vercel-auth
description: Set up, harden or debug authentication in a Payload CMS 3 app deployed on Vercel (Next.js, Postgres). Use when adding login, roles or access control to a Payload users collection, protecting frontend routes or draft preview with the Payload session, configuring PAYLOAD_SECRET / serverURL / csrf / cookies for Vercel production and preview deployments, wiring forgot-password email, API keys for cron or server-to-server calls, or when admin login "works locally but not on Vercel", users get logged out, or preview deployments reject the session.
---

# Payload auth on Vercel

Payload 3 (`payload`, `@payloadcms/next`) runs inside the Next.js app, so auth is the same code locally and on Vercel. What differs is the environment: secrets, the public URL, many preview URLs, serverless cold starts and no mail server. Most "works locally, broken on Vercel" bugs come from those.

Before changing anything, read `src/payload.config.ts`, the auth collection (usually `src/collections/Users.ts`) and `src/access/`. Keep the house patterns you find there.

## 1. The auth collection

`auth: true` on one collection is enough to start. `admin.user` in the config must point to it. For roles, field access and lockout, see [references/users-collection.md](references/users-collection.md).

Explicit options that matter on Vercel:

```ts
auth: {
  tokenExpiration: 60 * 60 * 8,   // seconds; default 7200
  maxLoginAttempts: 5,            // lockout is stored on the user doc, so it survives serverless instances
  lockTime: 10 * 60 * 1000,       // ms
  cookies: {
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'Lax',
    // domain: '.example.com',    // only if a sibling subdomain must read the cookie
  },
  // useSessions: true (default) keeps sessions on the user doc; logout really invalidates the token
},
```

Leave `depth` at 0. Put the few fields you need in the token with `saveToJWT: true` instead.

## 2. Environment variables (Vercel project settings)

| Var | Where | Why |
|---|---|---|
| `PAYLOAD_SECRET` | Production, Preview, Development | Signs JWTs and encrypts API keys. Use 32+ random bytes (`openssl rand -hex 32`). Rotating it logs everyone out and makes stored API keys unreadable. Never use `\|\| ''` without a check (see below). |
| `DATABASE_URL` | all | Sessions, lockout and reset tokens live in the DB. |
| `NEXT_PUBLIC_SERVER_URL` | Production | The canonical origin, e.g. `https://www.example.com`. |

Fail loudly instead of signing tokens with an empty secret:

```ts
if (!process.env.PAYLOAD_SECRET) throw new Error('PAYLOAD_SECRET is not set')
```

## 3. serverURL and csrf: the preview-deployment trap

When `serverURL` is set, Payload adds it to `csrf`. A non-empty `csrf` list means a cookie request whose `Origin` is not on the list is treated as logged out. On Vercel every preview deployment has its own origin, so logins on previews silently fail: the login call succeeds, but every later request is anonymous.

Build both lists from Vercel's system env vars:

```ts
const vercelOrigins = [process.env.VERCEL_URL, process.env.VERCEL_BRANCH_URL, process.env.VERCEL_PROJECT_PRODUCTION_URL]
  .filter(Boolean)
  .map((host) => `https://${host}`)

const serverURL =
  process.env.VERCEL_ENV === 'production'
    ? process.env.NEXT_PUBLIC_SERVER_URL
    : process.env.VERCEL_BRANCH_URL
      ? `https://${process.env.VERCEL_BRANCH_URL}`
      : process.env.NEXT_PUBLIC_SERVER_URL || 'http://localhost:3000'

export default buildConfig({
  serverURL,
  csrf: [serverURL, process.env.NEXT_PUBLIC_SERVER_URL, ...vercelOrigins].filter(Boolean) as string[],
  cors: [serverURL, ...vercelOrigins].filter(Boolean) as string[], // only needed if another origin calls the API
  // ...
})
```

Also add any custom domains that serve the same deployment (apex and `www`). If the app only uses the admin and server-side `payload.auth`, you can leave `serverURL` unset. `csrf` then stays empty and preview origins just work, but email links fall back to the request host.

## 4. Reading the user in the Next.js app

Server components, route handlers and server actions call the Local API with the incoming headers:

```ts
import config from '@payload-config'
import { headers } from 'next/headers'
import { getPayload } from 'payload'

const payload = await getPayload({ config })
const { user } = await payload.auth({ headers: await headers() })
if (!user) redirect('/admin/login')
```

- `headers()` makes the route dynamic. Do this only on pages that need the user, not in a shared layout of otherwise static pages.
- Local API calls default to `overrideAccess: true`. To enforce the user's access rules, pass `{ user, overrideAccess: false }` to `find` / `findByID` etc.
- Draft preview: check `payload.auth` in the preview route before `draftMode().enable()`, and validate the redirect path (relative paths only) so it isn't an open redirect.

### proxy.ts / middleware

Next 16 renamed `middleware.ts` to `proxy.ts`. Use it only as a quick gate: check whether the `payload-token` cookie exists (the name is `${cookiePrefix}-token`) and redirect if it doesn't. Don't call `getPayload` there. The real check stays in the page or handler, because a present cookie can be expired or revoked.

### Custom login forms

POST to `/api/users/login` with `credentials: 'include'`, or call `payload.login` in a server action and set the cookie yourself. Logout: `/api/users/logout`. The token is also returned in the JSON body. Set `removeTokenFromResponses: true` if no client needs it.

## 5. Email (forgot password, verify)

Without an email adapter, Payload logs mails to the console. On Vercel that means reset links end up in the function logs, and users never get them. Add one:

```ts
import { resendAdapter } from '@payloadcms/email-resend'

email: resendAdapter({
  apiKey: process.env.RESEND_API_KEY!,
  defaultFromAddress: 'cms@example.com',
  defaultFromName: 'Example CMS',
}),
```

Reset links use `serverURL`, so section 3 must be right for production. `forgotPassword.expiration` defaults to 1 h, and `minRequestInterval` (15 s) throttles repeat requests.

## 6. Machine access: cron, webhooks, other services

- **API keys:** set `auth: { useAPIKey: true }` (on a separate `api-users` collection if humans and machines need different rules). Send the header `Authorization: users API-Key <key>`, where the prefix is the collection slug. Keys are encrypted with `PAYLOAD_SECRET`.
- **JWT:** `Authorization: Bearer <token>`.
- **Vercel Cron:** don't use a Payload user. Check `Authorization: Bearer ${process.env.CRON_SECRET}` in the route, then call the Local API.
- **Preview Deployment Protection** blocks external callers before Payload sees the request. Use the protection-bypass secret header for automation, not by turning protection off.

## 7. Go-live checklist

- [ ] Fresh production DB: `/admin/create-first-user` is open to anyone until the first user exists. Create the admin right after the first deploy, or seed it.
- [ ] `PAYLOAD_SECRET` set in every Vercel environment, not empty, not committed.
- [ ] Logging in on a **preview** URL and opening a second admin page keeps you logged in (this checks section 3).
- [ ] Forgot-password email arrives, and its link points to the production domain.
- [ ] A user without the admin role can't change their own `roles` (field access, see the reference).
- [ ] `maxLoginAttempts` > 0 on public-facing auth collections.
- [ ] Every collection has explicit `access`. The default lets any logged-in user do everything.

## Debugging

| Symptom | Likely cause |
|---|---|
| Login returns 200, but the next request is anonymous | Origin not in `csrf` (preview URL, custom domain, `www` vs apex) |
| Everyone logged out after a deploy | `PAYLOAD_SECRET` changed or differs between environments |
| Works on localhost, cookie missing in production | `cookies.domain` set to a domain that doesn't match, or `secure` while on http |
| Reset email never arrives | No email adapter, so it went to the Vercel function logs |
| Static page suddenly dynamic or slow | `headers()` / `payload.auth` called in a shared layout |
| 401 from cron or scripts on previews | Vercel Deployment Protection, not Payload |
