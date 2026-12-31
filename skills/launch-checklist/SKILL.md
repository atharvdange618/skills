---
name: launch-checklist
description: Pre-launch audit for a website, web app, Expo mobile app, or Node/Express backend, including AI-based client projects. Runs the seo, web-quality-audit, and accessibility skills where they are installed, then checks the gaps no audit tool covers (legal pages, 404, analytics, forms, secrets, security headers, error monitoring, social proof, scarcity, pricing honesty, signup) plus app security checks that switch on by feature (auth, payments, uploads, LLM calls, CORS, database role) and, for Expo, whether the change can ship as an OTA or needs a new store binary, plus the App Store and Play submit checks a code scan cannot prove alone. Reports a pass/fail table before fixing anything. Triggers on /launch-checklist, and when the user says "ready to launch", "pre-launch check", "before I ship this", "go-live checklist", or "is this ready for production".
license: MIT
metadata:
  author: Atharv
  version: "1.8"
---

# Launch Checklist

Most launch problems are boring: no 404 page, a form that never got tested against the real backend, an API key sitting in the client bundle, a favicon that is still the framework default. A mobile launch adds a second class of boring failures: JS that needs native code the installed binary does not have, an OTA published without store copy, a versionCode Play has already seen, a reviewer who cannot sign in, a privacy label that does not match the SDKs. Audit tools catch the technical half. This skill runs them and then checks the half they can't see. Store review still decides after this table.

Same shape as `/ux-laws` and `/remove-vibecode`: find, report, ask, fix only what's approved.

## Workflow

1. **Context.** Read `package.json` and the routing layout (`app/`, `pages/`, `src/`). Note the project type (web, Expo mobile, API backend, or a mix) and the framework version, since file conventions differ (Next.js App Router uses `app/robots.ts`, `app/sitemap.ts`, `app/not-found.tsx`, `app/icon.png`; Vite and plain React use files in `public/`). Then list which features exist, since they decide which app security rows run: auth (and whether it's Clerk or custom), payments, file uploads, LLM SDK calls, an Express API, Postgres. For an Expo or React Native app, also list account creation, Google or other third-party login, digital goods, tracking SDKs, `expo-updates`, and whether this ship is a store binary or an OTA. Ask the user two things if the repo doesn't answer them: the production URL, and whether they expect EU/UK users. If the ship is a store binary, also ask whether a demo login works today and whether the App Store privacy labels or Play Data Safety form match runtime, since the repo cannot prove either. For an Expo app, also read the project's own release runbook if it has one (`notes/MAINTENANCE.md`, `RELEASING.md`, or similar) and follow that over this skill when they disagree.
2. **Delegate.** For web projects, run these skills in report-only mode and collect their findings. Don't repeat their checks. Skip them for a mobile-only or API-only repo. If a skill isn't installed, skip that pass and check its area yourself with the rows below, or mark it "not checked" in the report.
   - `seo` (if installed): robots.txt, sitemap.xml, meta titles and descriptions, canonical URLs, Open Graph and Twitter tags, structured data
   - `web-quality-audit` (if installed): performance (including page load speed and image optimization), mobile layout, broken links, general best practices
   - an accessibility audit skill (if installed, e.g. `design:accessibility-review`): alt text, contrast, keyboard access, labels
   If the site is deployed, prefer auditing the live URL over reading source, since that catches build and hosting problems too.
   If an accessibility skill is not installed, still check tap targets, labels, `:focus-visible`, dialog focus, and form errors against `~/.claude/docs/ui.md`. Do not mark those "not checked" just because a third-party skill is missing.
3. **Gap checks.** Work through the tables below against the repo. Rows marked *web* don't apply to a mobile-only or API-only repo. Rows in **Expo / store ship gate** run only when `package.json` depends on `expo` or `react-native`. Rows in **Store submit gate** run when that same app is going to the App Store or Play as a new binary, or when the user asks if it is ready for store review. An OTA still runs the ship-gate table. Recheck a dated store floor such as Play `targetSdk` against the live Play or Apple page before treating it as a pass.
4. **Report.** One table: item, status (pass / fail / needs a decision), file or evidence, one-line note. Put the delegated skills' findings in the same table so the user sees one list. Order by launch risk: security and broken things first, polish last. For Expo, put the OTA-vs-binary verdict in that table before any polish rows. For a store binary, put demo login, live backend, and privacy-label match next, because a reviewer who cannot use the app rejects it even when the code looks finished.
5. **Ask.** Confirm scope before editing: all fails, a subset, or report only. Do not run `eas update` or `eas build` unless the user asked to ship.
6. **Fix and verify.** Apply approved items. Run lint, typecheck, and tests. For forms, 404, and redirects, run the app with its normal start command and hit them, since reading the diff doesn't prove a form submits.

## Gap checks

| Item | How to check | Pass when |
|---|---|---|
| Secrets in client code | Grep for API keys, `sk_`, `secret`, and `NEXT_PUBLIC_*` / `VITE_*` / `EXPO_PUBLIC_*` vars that hold private values. Anything in a mobile bundle is public too | Only public-safe values reach the browser or app; `.env` is in `.gitignore` |
| HTTPS and security headers | Check `next.config.*`, `vercel.json`, `proxy.ts`, or hosting config for HSTS, CSP, `X-Content-Type-Options`, `Referrer-Policy` | Headers set in config, HTTP redirects to HTTPS |
| Forms | Find every `<form>` or submit handler. Check validation, loading state, success state, error toast, and that it hits a real endpoint. Submit the form empty | Each form has all four states and a test or a manual run against the real backend. The submit button stays enabled and explains what is missing. With custom auth, password fields have a show/hide toggle (Clerk ships one) |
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
| Destructive actions | Find delete, cancel, archive, and other destructive actions in the UI | Reversible ones (archive, delete to trash) happen at once with Undo (`app-patterns`). Irreversible ones ask for confirmation, name the object, name what will be lost with a count when there is one, and put both outcomes on the buttons (`Keep folder` / `Delete folder`). `Are you sure?` with `Cancel` / `OK` fails. `Cancel` next to `Cancel subscription` fails. They show an error if they fail |
| Social proof (*web*) | Testimonials, ratings, logos, user counts on the marketing or signup page | Proof sits next to the CTA it supports. Numbers are specific and come from real data or a source the user provided. Invented names, ratings, or counts fail. A portfolio with no proof marks this "needs a decision" |
| Scarcity and urgency | Seat counts, stock, cohort caps, launch deadlines, countdown timers | Skip if the page shows no limit or timer. A limit shown in the UI matches live data. At zero the action closes or becomes a waitlist. A timer that resets on refresh fails |
| Pricing honesty | Pricing page, strikethrough prices, "was" amounts | A crossed-out price is a real price that was charged, or the row is skipped. Invented anchors fail |
| Try before signup (*web*) | First-run or landing path into the product | Needs a decision when the product cannot run without an account. Where it can: the visitor completes the core action before email, card, or phone |
| FAQ | Look for a FAQ section or page | Needs a decision: useful for products and services, skip for a portfolio or blog |

## Expo / store ship gate

Run this table for an Expo or React Native app that is about to ship. The verdict is OTA or new binary. An OTA that needs native code the installed app lacks will crash it.

| Item | How to check | Pass when |
|---|---|---|
| JS-only vs native change | Diff against the last store tag or release commit. Look at `package.json` native deps, `app.config.*` / `app.json`, config plugins, permissions, `android/`, `ios/`, local native modules, launcher icon, splash, and widgets | JS, assets bundled by Metro, and docs only: OTA is eligible. Any native dep, SDK hop, plugin, permission, manifest, icon, splash, or widget native change: fail OTA and require a version bump plus a new store build |
| `runtimeVersion` vs installed binaries | Read `runtimeVersion` in app config. If the policy is `appVersion`, an OTA reaches every install with that same `version`, including older builds of that version that predate a native dep | Every binary that will receive the update already contains the native code the new JS needs. If two binaries share a version string but not native code, bump `version` before any OTA |
| What's-new / store copy | Find the in-app what's-new file and the store notes. Read the project runbook for when copy must be written | Copy for this ship is written before publish. An OTA entry that needs an id assigned at publish is recorded after publish and carried by the next update, if that is the project's rule |
| Changelog and channel | Read `CHANGES.md` or the project's release notes, EAS channel, and `--platform` flags from the runbook | After publish, the notes record date, runtime, channel, source commit, and update group. The publish command matches the runbook (`--platform`, `--environment`, channel) |
| Source maps | If Sentry (or similar) is in the app, find the post-OTA sourcemap step | Sourcemaps from this export are uploaded after the OTA so production stacks stay readable |
| Sideload / GitHub APKs | Check whether the project also ships binaries that embed no update channel | Those installs are called out as needing a new APK. They do not receive the OTA |
| Store binary fields | For a new store build: `version`, Android `versionCode` / iOS build number, EAS production env vars | Version and build number are unused on the store. Production env has the full variable set the release build needs |

## Store submit gate

Run this table when an Expo or React Native app is going to the App Store or Play as a new binary, or when the user asks if it is ready for store review. Code and config can fail a row. A row that lives in App Store Connect, Play Console, or a live login is `needs a decision` until the user confirms it. Reading the repo cannot prove a demo password still works.

| Item | How to check | Pass when |
|---|---|---|
| Demo login and live backend | Account-based app: look for review-note credentials and a demo mode. Grep the release config for `localhost`, `127.0.0.1`, staging hosts, or a paused API. Ask whether the backend stays up through review | Review notes give a working demo account or a full demo mode, with the tap path to features behind login or payment. The release build talks to the production backend, and that backend is reachable. Apple requires this for account-based apps |
| Review notes and screenshots | Find store notes and screenshot assets if they live in the repo (`fastlane`, `store/`, metadata). Otherwise ask | Notes name non-obvious features and every in-app purchase. Screenshots show the app in use, not only a splash or login screen. Apple 2.3.3 |
| Privacy labels and Data Safety | List every SDK that collects or shares data: auth, analytics, crash, ads, AI. Compare with the labels the user says are filled in App Store Connect or Play Console | Apple privacy labels and the Play Data Safety form match runtime, including every SDK. Play requires the form even when the app collects nothing, plus a privacy policy link. Mark `needs a decision` if the console was not opened |
| Privacy policy in the app | Find the in-app privacy link and the store listing URL | The policy is reachable from inside the app and is the URL on the store listing. The gap-check privacy row still applies |
| Account deletion | Apps that create accounts: find the in-app delete flow. Play: find the public web deletion URL | Delete is an in-app path that removes the account and its data, not a mailto or a deactivate toggle. Signing in again does not restore the old account. Play also requires a working web page where a user can request deletion without reinstalling. Test on a device; mark the live test `needs a decision` if it was not run |
| Permission reasons | iOS: `Info.plist` or Expo `ios.infoPlist` / plugin permission strings. Android: `app.json` / `app.config` permissions and Play declarations for sensitive ones | Each sensitive permission has a reason that names the real feature. A generic default string fails. A sensitive Android permission with no matching core feature fails |
| Privacy manifest | iOS: `PrivacyInfo.xcprivacy`, or Expo `ios.privacyManifests`. Check required-reason APIs used by the app and by SDKs (`UserDefaults`, file timestamps, boot time, disk space, active keyboard) | The app ships a privacy manifest that declares those APIs and reasons. On managed Expo, `ios.privacyManifests` is set so prebuild can write the file. Expo docs note that some static SDK manifests still need the same reasons copied into the app config |
| Digital goods billing | Find StoreKit, Play Billing, RevenueCat, or `react-native-iap`. Also find Stripe or another checkout used for unlocks, subscriptions, or premium content | Digital goods and subscriptions sold in the store app go through Apple in-app purchase and Play Billing, unless a documented exemption or enrolled alternative-billing program applies. Restorable purchases have a visible Restore control. Physical goods and web checkout stay on Stripe or similar. The Stripe webhook rows still run for those |
| Third-party login on iOS | Google, Facebook, X, or similar used to create the primary account | The iOS app also offers an equivalent login that collects only name and email, lets the user hide the email, and does not use app activity for ads without consent. Sign in with Apple is the usual equivalent. Clerk Google sign-in on iOS hits this row. Apple 4.8 |
| Tracking prompt | Tracking or ads SDKs, IDFA use, cross-app retargeting | App Tracking Transparency runs before tracking, with `NSUserTrackingUsageDescription`. No tracking SDK means skip |
| Third-party AI consent | Personal data sent to OpenAI, Anthropic, Google, or another model API | Before that data leaves, a consent screen names the provider and the data types. Apple 5.1.2 |
| Play target API | Read `targetSdkVersion` / Expo `android.targetSdkVersion` or the Gradle value. Recheck [Play's target API page](https://support.google.com/googleplay/android-developer/answer/11926878) | The binary meets the current Play floor for new apps and updates. As of 31 December 2026 that floor is API 36, after the 31 August 2026 date and the 1 November 2026 extension window. Wear, Automotive, TV, and XR have their own floors on that page |
| OTA disclosure | `expo-updates`, CodePush, or another JS bundle updater | Updates stay inside Apple 2.5.2: they do not download code that adds or changes features beyond the reviewed app. Review notes name the updater. The ship-gate table still decides OTA vs new binary |
| Placeholder and debug leftovers | Grep the release tree for lorem, dummy users, `example.com`, debug menus, and test purchase flags | The store build has real content, no debug-only screens, and no placeholder copy |

## App security checks

Run a row only when its trigger exists in the repo. A static site may skip this whole table; an AI client project with payments will hit most of it. For a deeper pass, offer `security-review` after the report.

| Trigger | Item | How to check | Pass when |
|---|---|---|---|
| Custom auth (not Clerk or another hosted provider) | Account safety | Read the login, signup, and reset handlers | Sessions reset on password change, reset links expire and work once, login and reset give the same response for known and unknown emails, failed logins and reset requests are rate limited |
| Cookies set by your own code | Cookie flags | Grep `cookies().set`, `res.cookie`, `Set-Cookie` | `HttpOnly`, `Secure`, `SameSite=Lax` or stricter on anything session-like |
| Cookie auth plus forms or mutations outside Next server actions | CSRF | Check Express routes and API routes that change data | `SameSite` cookies plus an origin check or CSRF token. Next server actions check origin already |
| Public or unauthenticated form | Spam and malicious submissions | Read the submit handler and its endpoint. Check server-side validation, rate limiting, and abuse checks such as a honeypot, a time trap, or a captcha or Turnstile style challenge. Client-side checks alone don't count | Validation and limits run on the server, repeated or automated submits are throttled or rejected, and no anti-spam package was added without asking first (see Rules) |
| Payments (Stripe or similar) | Webhooks and prices | Read the webhook handler and checkout creation. Skip this row for a store app whose only paid unlocks go through in-app purchase or Play Billing | Webhook verifies the signature against the raw body; price comes from a server-side price ID, never the request body |
| Payments (Stripe or similar) | Duplicate charges and credits | Read order creation, the pay button, and the webhook handler. Skip this row for a store app whose only paid unlocks go through in-app purchase or Play Billing | Order or checkout creation carries an idempotency key (Stripe `idempotencyKey`; for Razorpay, a client-generated order key behind a DB unique constraint). The webhook handler records each event or payment ID once, so a retried webhook or a double tap never charges or credits twice |
| File uploads | Upload limits | Read the upload route or presigned URL code | Allowlist of MIME types and a size cap, checked on the server |
| LLM SDK calls | AI cost and misuse | Read every route that calls the model | Per-user rate limit and token cap; the user must be signed in or otherwise limited; the model gets no tools or data beyond what that user may access, so a prompt injection can't reach other users' data |
| Express or other public API | Request limits and CORS | Check `express.json()` options and CORS config | Body size limit set on purpose; CORS origin is an explicit list, never `*` with credentials |
| Postgres | Database role | Check which role the app's connection string uses | App runs as a least-privilege role, not the owner or superuser role |

## Rules

- Legal pages: you can draft a privacy policy or terms from what the code actually collects, but say plainly that a generated legal page is a starting point, not legal protection. Never invent a company name, address, or jurisdiction; ask for them.
- "Needs a decision" is a valid status. Don't manufacture a fail for something the site doesn't need.
- Don't add a package (cookie banner lib, analytics SDK) without asking first.
- For Expo, the project runbook wins when it names a channel, platform flag, what's-new rule, or OTA-vs-binary rule this table only summarizes.
- Store review still decides after a clean scan. Recheck Apple's guidelines and Play Console Help when a dated floor or a console-only row decides the ship. Keep this skill's own wording.
- A store-submit row that needs App Store Connect, Play Console, or a live demo login stays `needs a decision` until the user confirms it.
