---
name: app-patterns
description: Audit how a web app, Expo app, or SaaS dashboard behaves (optimistic updates, caching, autosave, debounce, undo, command palette, shortcuts, bulk actions, filters, error recovery, mobile sheets, safe areas, OTP autofill) and offer to fix the gaps the user picks. Triggers on /app-patterns, and when the user says an app feels slow or laggy to use, asks which UX patterns it is missing, or wants a power-user or SaaS patterns pass.
license: MIT
metadata:
  author: Atharv
  version: "1.1"
---

# App Patterns Audit

`/remove-vibecode` checks how an app looks and `/ux-laws` checks how it fits perception and memory. This one checks behavior: what happens when the user clicks, types, waits, fails, or comes back. Most gaps here are invisible in a screenshot and obvious after a minute of real use: a like button that waits on the network, a search box that fires a request per keystroke, a deleted row with no way back.

Same shape as the other audits: find, report, ask, fix only what's approved.

## Workflow

1. **Context.** Read `package.json` and the routing layout. Note the platform (web, Expo, or both), the data layer (TanStack Query, SWR, RSC, raw `fetch`), and which UI libraries are installed (cmdk, Radix, @gorhom/bottom-sheet, expo-image). Then list the features present: mutations, lists or tables, long forms, search, paid tiers, nested menus. Features decide which rows run; the "Applies when" column is the switch.
2. **Scan.** Work through every table below whose trigger matches. Skip `node_modules`, `.next`, `dist`, `build`. Many rows need you to read the component and judge, not grep; say which ones you judged.
3. **Report.** One table: pattern, status (pass / fail / needs a decision), file:line or component, one line on what the user hits because of it. Order by how often a user meets the gap: mutations and loading first, power-user extras last.
4. **Ask.** Confirm scope before editing: all fails, a subset, or report only.
5. **Fix.** Apply approved items with the libraries already installed. Run lint, typecheck, and tests.
6. **Verify.** Run the app with the project's normal start command (argent on a device for Expo) and walk each changed flow: click the optimistic toggle with the network throttled, type in the debounced search and watch the network tab, delete and undo. Reading the diff proves none of these.

## Data and feedback

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Optimistic updates | Toggles, likes, reorders, inline edits, adding to a list | Mutation handlers that `await` the server before the UI changes; `useMutation` without `onMutate` | UI changes at once, rolls back and shows an error if the server refuses. Payments and irreversible actions still wait for the server |
| Server cache | Any server data | Raw `useEffect` + `fetch`, or two data layers fetching the same thing | One cache layer. Revisiting a screen shows cached data at once and refetches in the background; `staleTime` set on purpose, not left at the default by accident. Refetches when the window regains focus and when the network comes back. Balances, stock counts, and anything where old data costs money skip the cached view and wait for fresh data |
| Loading, empty, error | Every async list, card, or screen | Each `isLoading` / `isError` / empty array branch | Loading shows a skeleton shaped like the content, only for loads over ~300ms, built from the same component as the loaded state so nothing jumps when data lands. Empty state names the next action. Error says what failed and offers retry |
| Autosave | Editors, long forms, settings with many fields | Forms with a single Save button at the bottom and no draft handling | Saves about 1s after typing stops, shows "Saving" / "Saved", and keeps a draft if the user leaves mid-edit |
| Debounce | Search-as-you-type, filter inputs that hit the API | `onChange` handlers that call `fetch` or set a query key directly | Waits 200 to 300ms after the last keystroke, and drops the stale request (`AbortController` or query keys) so an old response never overwrites a new one |
| Throttle | `scroll`, `resize`, `mousemove`, `pointermove` handlers doing work | Grep `addEventListener('scroll'` and friends | Work runs at most once per frame (`requestAnimationFrame`) on a passive listener, or the handler is replaced by `IntersectionObserver`, `ResizeObserver`, or CSS |
| Double submit | Every submit or pay button, and any action that creates a record | Buttons that stay enabled while the request is pending; create requests with no `Idempotency-Key` header | Button disables and shows progress until the request settles. The client makes a UUID when the user starts the action and sends it as `Idempotency-Key` on every retry; our own API stores it (unique constraint) and returns the first result for a repeat. For payments, `launch-checklist` covers the provider side |

## Power users

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Command palette | Roughly 10+ routes or many actions; daily-use dashboards | Look for `cmdk` or a `⌘K` / `Ctrl+K` handler | Needs a decision on small apps. Where it exists: opens on `⌘K` / `Ctrl+K`, searches routes and actions, keyboard only |
| Keyboard shortcuts with hints | Actions users repeat many times a session | `keydown` handlers; tooltips and menu items | Frequent actions have shortcuts. Menus, tooltips, and the command palette show them in `<kbd>`, with `⌘` on Mac and `Ctrl` elsewhere. Shortcuts stay quiet while focus is in an input, textarea, or `contenteditable` |
| Bulk actions | Tables or lists where users act on many rows | Rows with only per-row actions | Row checkboxes, select all, shift-click range, and an action bar showing the selected count |
| Filters in the URL | Data tables, search results | Filter state held in `useState` or a store only | Filters and sort live in search params, so reload, back, and a shared link keep them. Active filters show as chips with a clear-all |
| One data table | Two or more tables in the app | Compare table components | One table component (TanStack Table if installed) reused, so sorting, empty state, and pagination behave the same everywhere |
| Undo over confirm | Reversible destructive actions: archive, remove from list, delete to trash | `confirm()` or a confirm dialog on an action the backend can reverse | Action happens at once with a toast offering Undo for 5 to 10s; the toast has `role="status"`. A soft delete (a `deletedAt` column) backs it; a delayed request only when the backend can't soft delete, since closing the tab inside the window loses the action. Irreversible deletes keep the confirm dialog (`launch-checklist` checks those) |
| Persistent sidebar | Dashboards with 5+ sections | The layout component | Sidebar stays across routes, marks the current item, and collapses to a drawer on mobile |
| Tier indicators | Paid plans or feature limits | Features gated by plan | Locked features stay visible, name the plan they need, and link to upgrade. The server enforces the limit too |

## Recovery

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Error boundaries | Every app | `app/**/error.tsx`, `ErrorBoundary`, Expo Router `ErrorBoundary` exports | A render error shows a screen with what happened and a retry, never a blank page. Errors reach the monitoring tool |
| Form validation timing | Every form | Validation on every keystroke from the start, or only on submit | Validates a field on blur, then live once it has an error. Errors sit next to the field. A server error keeps everything the user typed |
| Failed requests | Any network call, mobile above all | Query `retry` config; what the screen shows offline | Retries transient failures, shows cached data with a stale or offline note, and offers a manual retry |

## Mobile (Expo / React Native)

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Safe areas | Every screen (also web) | Hardcoded top or bottom padding for the status bar or home indicator; on web, the viewport meta tag and fixed headers or bottom bars | Insets from `react-native-safe-area-context` (or the navigator's own) on content near the edges. Web: `viewport-fit=cover` in the viewport meta and `env(safe-area-inset-*)` padding on fixed edges, so nothing tappable sits under the notch or home indicator |
| Predictive back | Android | `android.predictiveBackGestureEnabled` in the app config; `BackHandler` usage | Enabled, and every screen with custom back handling tested with the gesture |
| Swipe-to-dismiss sheets | Bottom sheets, modals | Sheet and modal components | Sheets follow the finger and close past a distance or on a fast flick, and on a backdrop tap. A visible close button stays. Use the installed sheet library (`@gorhom/bottom-sheet`, Vaul on web) or `presentation: 'formSheet'` |
| OTP autofill | One-time code inputs (also web) | OTP `TextInput` / `<input>` props | RN: `textContentType="oneTimeCode"` and `autoComplete="sms-otp"`. Web: `autocomplete="one-time-code"` with `inputmode="numeric"`. One input, not one box per digit. The SMS ends with a line like `@yourdomain.com #123456` so the code binds to the domain |
| Continuous corners | Rounded views on iOS (also web) | `borderRadius` styles on cards and buttons | `borderCurve: 'continuous'` beside `borderRadius` (iOS only; Android ignores it). Web: `corner-shape: squircle` beside the existing `border-radius`; only Chromium draws it and other browsers ignore it |
| Image placeholders | Remote images in lists or feeds (also web) | Image components with no placeholder | `expo-image` with a `placeholder` blurhash and a short `transition`; the hash is stored with the image. Web: `next/image` with `placeholder="blur"` |

## Menus and navigation (web)

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Safe triangle | Hover menus with nested submenus | Custom `onMouseEnter` / `onMouseLeave` menus | Moving the pointer diagonally toward a submenu keeps it open. Radix and Headless UI menus handle this; custom ones need a pointer-path check or a short close delay |
| View transitions | List-to-detail navigation with a shared element (a card that becomes the page header) | Route changes that cut instantly between related screens | Needs a decision. Check what the installed React and Next versions support. Without them: `document.startViewTransition` for changes on one page, `@view-transition { navigation: auto; }` between pages, the same `view-transition-name` on the element in both views. Under 300ms, and off under reduced motion |
| Prefetch | Links to likely next pages | `prefetch={false}` on `Link`; static routes forced dynamic | Prefetch left on for likely next pages; marketing and docs routes render static. Outside what the router already prefetches, a `<script type="speculationrules">` prerenders same-site links with `eagerness: "moderate"`, excluding logout and any link whose GET changes data or fires analytics. Read each excluded route; grep can't prove a GET is side-effect free |

## Rules

- "Needs a decision" is a valid status. A three-screen app has no use for a command palette or bulk actions; report the row and move on.
- Build with what's installed. Adding a package (cmdk, a bottom sheet, blurhash tooling) needs the user's yes first, with what it does and why it beats writing it by hand.
- Animation and visual details for these patterns follow `~/.claude/docs/ui.md`.
