---
name: launch-checklist
description: Pre-launch audit for a website, web app, Expo mobile app, or Node/Express backend, including AI-based client projects. Runs the seo, web-quality-audit, and accessibility skills where they are installed, then checks the gaps no audit tool covers (legal pages, 404, analytics, forms, secrets, security headers, error monitoring) plus app security checks that switch on by feature (auth, payments, uploads, LLM calls, CORS, database role). Reports a pass/fail table before fixing anything. Triggers on /launch-checklist, and when the user says "ready to launch", "pre-launch check", "before I ship this", "go-live checklist", or "is this ready for production".
license: MIT
metadata:
  author: Atharv
  version: "1.3"
---

# Launch Checklist

Most launch problems are boring: no 404 page, a form that never got tested against the real backend, an API key sitting in the client bundle, a favicon that is still the framework default. Audit tools catch the technical half. This skill runs them and then checks the half they can't see.

Same shape as `/ux-laws` and `/remove-vibecode`: find, report, ask, fix only what's approved.

## Workflow

1. **Context.** Read `package.json` and the routing layout (`app/`, `pages/`, `src/`). Note the project type (web, Expo mobile, API backend, or a mix) and the framework version, since file conventions differ (Next.js App Router uses `app/robots.ts`, `app/sitemap.ts`, `app/not-found.tsx`, `app/icon.png`; Vite and plain React use files in `public/`). Then list which features exist, since they decide which app security rows run: auth (and whether it's Clerk or custom), payments, file uploads, LLM SDK calls, an Express API, Postgres. Ask the user two things if the repo doesn't answer them: the production URL, and whether they expect EU/UK users.
2. **Delegate.** For web projects, run these skills in report-only mode and collect their findings. Don't repeat their checks. Skip them for a mobile-only or API-only repo. If a skill isn't installed, skip that pass and check its area yourself with the rows below, or mark it "not checked" in the report.
   - `seo` (if installed): robots.txt, sitemap.xml, meta titles and descriptions, canonical URLs, Open Graph and Twitter tags, structured data
   - `web-quality-audit` (if installed): performance (including page load speed and image optimization), mobile layout, broken links, general best practices
   - an accessibility audit skill (if installed, e.g. `design:accessibility-review`): alt text, contrast, keyboard access, labels
   If the site is deployed, prefer auditing the live URL over reading source, since that catches build and hosting problems too.
3. **Gap checks.** Work through both tables below against the repo. Rows marked *web* don't apply to a mobile-only or API-only repo.
4. **Report.** One table: item, status (pass / fail / needs a decision), file or evidence, one-line note. Put the delegated skills' findings in the same table so the user sees one list. Order by launch risk: security and broken things first, polish last.
5. **Ask.** Confirm scope before editing: all fails, a subset, or report only.
6. **Fix and verify.** Apply approved items. Run lint, typecheck, and tests. For forms, 404, and redirects, run the app with its normal start command and hit them, since reading the diff doesn't prove a form submits.

## Gap checks

| Item | How to check | Pass when |
|---|---|---|
| Secrets in client code | Grep for API keys, `sk_`, `secret`, and `NEXT_PUBLIC_*` / `VITE_*` / `EXPO_PUBLIC_*` vars that hold private values. Anything in a mobile bundle is public too | Only public-safe values reach the browser or app; `.env` is in `.gitignore` |
| HTTPS and security headers | Check `next.config.*`, `vercel.json`, `proxy.ts`, or hosting config for HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy` | Headers set in config, HTTP redirects to HTTPS |
| Forms | Find every `<form>` or submit handler. Check validation, loading state, success state, error toast, and that it hits a real endpoint | Each form has all four states and a test or a manual run against the real backend. With custom auth, password fields have a show/hide toggle (Clerk ships one) |
| Custom 404 (*web*) | `app/not-found.tsx`, `pages/404.tsx`, or the host's fallback | Exists, matches the site, links back home |
| Error monitoring | Look for Sentry, PostHog, or similar init | Production errors reach somewhere the user will see them |
| Analytics | Look for the analytics script or SDK | Installed, fires only in production, and the user knows which tool it is. UTM params from a test link show up in the tool (no redirect strips them) |
| Cookie consent (*web*) | Depends on analytics and audience. Cookieless tools (Plausible, Vercel Analytics, PostHog cookieless mode) often need no banner. Cookie-based analytics or ads with EU/UK visitors do | Mark "needs a decision" and explain; never add a banner by reflex |
| Privacy policy | Route exists and is linked from the footer (mobile: reachable in the app and set as the store listing URL) | Exists if the project collects any personal data (forms, analytics, auth). App stores require one. Shows a last updated date |
| Terms page | Route exists and is linked | Exists if users sign up, pay, or post content. Optional for a plain portfolio. Shows a last updated date |
| Favicon and app icons | `favicon.ico`, `apple-touch-icon` (180x180), `icon.png` or manifest icons | Custom icons, not the framework default |
| Social share image (*web*) | OG image at 1200x630, referenced in metadata | Renders in a link preview (check with the live URL if deployed) |
| Clear CTA and mobile nav (*web*) | Read the home page hero; open the nav at 375px width | One primary action, visible without scrolling on mobile. Nav opens, closes, and reaches every page at 375px |
| Mobile responsive (*web*) | Open the site at 375px and at a desktop width, live URL preferred. Check for horizontal scrolling, overlapping or clipped content, and tap targets under about 44px | No horizontal scroll at 375px, content reflows without overlap, nav and primary actions stay reachable and tappable. Detailed layout findings come from `web-quality-audit`; don't repeat its checks |
| Image optimization (*web*) | Delegate to `web-quality-audit` for findings and the `performance` skill for fixes. Check the live page weight and the formats actually served | Images compressed and correctly sized: WebP or AVIF with fallbacks, `srcset` where sizes vary, no oversized hero or above-fold image. Budgets live in `performance`; this row reports the verdict against them, it does not restate them |
| Page load speed (*web*) | Delegate to `web-quality-audit` on the live URL when deployed, else a local production build. Record LCP, CLS, and total page weight | Meets the `performance` budgets, with LCP under 2.5s as the `web-quality-audit` bar. `perf-review` covers runtime cost, not loading, so don't use it for this row |
| Destructive actions | Find delete, cancel, and other irreversible actions in the UI | Each asks for confirmation, names what will be lost, and shows an error if it fails |
| FAQ | Look for a FAQ section or page | Needs a decision: useful for products and services, skip for a portfolio or blog |

## App security checks

Run a row only when its trigger exists in the repo. A static site may skip this whole table; an AI client project with payments will hit most of it. For a deeper pass, offer `security-review` after the report.

| Trigger | Item | How to check | Pass when |
|---|---|---|---|
| Custom auth (not Clerk or another hosted provider) | Account safety | Read the login, signup, and reset handlers | Sessions reset on password change, reset links expire and work once, login and reset give the same response for known and unknown emails, failed logins and reset requests are rate limited |
| Cookies set by your own code | Cookie flags | Grep `cookies().set`, `res.cookie`, `Set-Cookie` | `HttpOnly`, `Secure`, `SameSite=Lax` or stricter on anything session-like |
| Cookie auth plus forms or mutations outside Next server actions | CSRF | Check Express routes and API routes that change data | `SameSite` cookies plus an origin check or CSRF token. Next server actions check origin already |
| Public or unauthenticated form | Spam and malicious submissions | Read the submit handler and its endpoint. Check server-side validation, rate limiting, and abuse checks such as a honeypot, a time trap, or a captcha or Turnstile style challenge. Client-side checks alone don't count | Validation and limits run on the server, repeated or automated submits are throttled or rejected, and no anti-spam package was added without asking first (see Rules) |
| Payments (Stripe or similar) | Webhooks and prices | Read the webhook handler and checkout creation | Webhook verifies the signature against the raw body; price comes from a server-side price ID, never the request body |
| Payments (Stripe or similar) | Duplicate charges and credits | Read order creation, the pay button, and the webhook handler | Order or checkout creation carries an idempotency key (Stripe `idempotencyKey`; for Razorpay, a client-generated order key behind a DB unique constraint). The webhook handler records each event or payment ID once, so a retried webhook or a double tap never charges or credits twice |
| File uploads | Upload limits | Read the upload route or presigned URL code | Allowlist of MIME types and a size cap, checked on the server |
| LLM SDK calls | AI cost and misuse | Read every route that calls the model | Per-user rate limit and token cap; the user must be signed in or otherwise limited; the model gets no tools or data beyond what that user may access, so a prompt injection can't reach other users' data |
| Express or other public API | Request limits and CORS | Check `express.json()` options and CORS config | Body size limit set on purpose; CORS origin is an explicit list, never `*` with credentials |
| Postgres | Database role | Check which role the app's connection string uses | App runs as a least-privilege role, not the owner or superuser role |

## Rules

- Legal pages: you can draft a privacy policy or terms from what the code actually collects, but say plainly that a generated legal page is a starting point, not legal protection. Never invent a company name, address, or jurisdiction; ask for them.
- "Needs a decision" is a valid status. Don't manufacture a fail for something the site doesn't need.
- Don't add a package (cookie banner lib, analytics SDK) without asking first.
