---
name: app-patterns
description: Audit how a web app, Expo app, or SaaS dashboard behaves (optimistic updates, caching, autosave, debounce, undo, uploads, streaming, pending navigation, background jobs, onboarding, defaults, forms, dialogs, command palette, shortcuts, bulk actions, filters, error recovery, mobile sheets, safe areas, OTP autofill) and offer to fix the gaps the user picks. Triggers on /app-patterns, and when the user says an app feels slow or laggy to use, asks which UX patterns it is missing, or wants a power-user or SaaS patterns pass.
license: MIT
metadata:
  author: Atharv
  version: "1.4"
---

# App Patterns Audit

`/remove-vibecode` checks how an app looks and `/ux-laws` checks how it fits perception and memory. This one checks behavior: what happens when the user clicks, types, waits, fails, or comes back. Most gaps here are invisible in a screenshot and obvious after a minute of real use: a like button that waits on the network, a search box that fires a request per keystroke, a deleted row with no way back.

Same shape as the other audits: find, report, ask, fix only what's approved.

## Workflow

1. **Context.** Read `package.json` and the routing layout. Note the platform (web, Expo, or both), the data layer (TanStack Query, SWR, RSC, raw `fetch`), and which UI libraries are installed (cmdk, Radix, @gorhom/bottom-sheet, expo-image). Then list the features present: mutations, lists or tables, long forms, search, file uploads, AI chat or generation, long jobs, item-to-item browsing, onboarding, settings defaults, paid tiers, nested menus. Features decide which rows run; the "Applies when" column is the switch.
2. **Scan.** Work through every table below whose trigger matches. Skip `node_modules`, `.next`, `dist`, `build`. Many rows need you to read the component and judge, not grep; say which ones you judged.
3. **Report.** One table: pattern, status (pass / fail / needs a decision), file:line or component, one line on what the user hits because of it. Order by how often a user meets the gap: mutations and loading first, power-user extras last.
4. **Ask.** Confirm scope before editing: all fails, a subset, or report only.
5. **Fix.** Apply approved items with the libraries already installed. Run lint, typecheck, and tests.
6. **Verify.** Run the app with the project's normal start command (argent on a device for Expo) and walk each changed flow: click the optimistic toggle with the network throttled, type in the debounced search and watch the network tab, delete and undo, pick a file and leave the form unsaved, navigate away from a long job, leave a dirty form, try a default and then change it, submit a form empty and watch the submit button stay put, open and close a dialog with the keyboard. Reading the diff proves none of these.

## Data and feedback

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Optimistic updates | Toggles, likes, reorders, inline edits, adding to a list | Mutation handlers that `await` the server before the UI changes; `useMutation` without `onMutate` | UI changes at once, rolls back only that change and shows an error if the server refuses. Payments, bookings, and irreversible actions still wait for the server |
| Server cache | Any server data | Raw `useEffect` + `fetch`, or two data layers fetching the same thing | One cache layer. Revisiting a screen shows cached data at once and refetches in the background without moving the page; `staleTime` set on purpose, not left at the default by accident. Refetches when the window regains focus and when the network comes back. Main screens persist that cache on the device, keyed per user, excluding passwords and payments, and wipe it on log out. Balances, stock counts, and anything where old data costs money skip the cached view and wait for fresh data |
| Loading, empty, error | Every async list, card, or screen | Each `isLoading` / `isError` / empty array branch | Loading shows a skeleton that matches the real layout box for box, only for loads over ~300ms, built from the same component as the loaded state so nothing jumps when data lands. Each part appears as soon as its own data arrives. A full-page spinner fails this row. Empty state names the next action. Error says what failed, then what to do, and offers retry |
| Autosave | Editors, long forms, settings with many fields | Forms with a single Save button at the bottom and no draft handling | Saves about 1s after typing stops, reuses the button words (`Save changes` → `Saving changes…` → `Changes saved`), and keeps a draft if the user leaves mid-edit |
| Debounce | Search-as-you-type, filter inputs that hit the API | `onChange` handlers that call `fetch` or set a query key directly | Waits 200 to 300ms after the last keystroke, keeps the old results on screen until the new ones arrive, and drops the stale request (`AbortController` or query keys) so an old response never overwrites a new one |
| Throttle | `scroll`, `resize`, `mousemove`, `pointermove` handlers doing work | Grep `addEventListener('scroll'` and friends | Work runs at most once per frame (`requestAnimationFrame`) on a passive listener, or the handler is replaced by `IntersectionObserver`, `ResizeObserver`, or CSS |
| Pressed state and double submit | Every button; every submit or pay button, and any action that creates a record | Buttons with no pressed or `:active` state; native `disabled` while pending, which drops keyboard focus; a spinner that changes the button width; create requests with no `Idempotency-Key` header | Every button shows a pressed state within 100ms (`ui.md`). While a request is in flight the button keeps its width, shows progress only after 1s, uses `aria-disabled="true"` rather than native `disabled`, and ignores a second tap in the handler. It works again if the request fails. The client makes a UUID when the user starts the action and sends it as `Idempotency-Key` on every retry; our own API stores it (unique constraint) and returns the first result for a repeat. For payments, `launch-checklist` covers the provider side |

## Waits

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Upload on select | A form or composer that takes a file | Upload starts only on Save; selected files are public before the record exists | Upload starts as soon as the file is picked, while the user fills the rest of the form. Save attaches the file, or waits for the upload to finish. The file stays private until then. Files that never get saved are deleted. A partial failure reports both counts and retries only the rest: `9 photos uploaded, 3 failed` with `Retry 3 photos` |
| Stream AI answers | Chat, generation, or any token stream | The UI waits for the full response; Stop only hides the client | The first tokens show within 1s. Scroll stays put unless the user is already at the bottom. Stop is visible, and it stops the request on the server too |
| Step-by-step progress | Work that can take longer than 3s and has real stages | A spinner on a multi-step job; invented steps such as "Almost done"; a delay added so the wait looks thorough | Real steps tick off as they happen. Partial results show as soon as there are any. A step appears only when the work actually does it. Everyday actions such as opening a tab stay instant |
| Prefetch the next items | Feeds, inboxes, galleries, any sequential item view | Opening the next item always starts from a blank load | While the user looks at one item, the start of the next 3 loads in the background. If the last load was slow, prefetch only 1. Drop prefetched items more than 5 behind |
| Pending navigation | Pages that often take about a second | The current page unmounts into a blank or spinner as soon as the link is clicked | The current page stays up until the next one is ready. A thin bar appears on top after 300ms. A failed load says so and leaves the old page usable |
| Time remaining | Waits longer than 10s | A spinner or looping bar with no remaining time and no current step | Remaining time comes from real progress and is rounded up. When time cannot be known, show the step the work is on |
| Background jobs | Uploads, exports, and other long jobs | The job dies or disappears when the user changes page | The job keeps running across a page change. A small corner panel shows it, offers retry if it fails, and warns before the tab closes while it is still running |

## Onboarding and defaults

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Keep what's theirs | Editors, drafts, trials, streaks, or any work the user can lose by leaving | Navigate away from a dirty form; trial or streak expiry with no warning | Leaving with unsaved work asks first, or autosave already kept a draft. A real expiry warns ahead of time and names what will be lost, plus one action to keep it |
| Make it theirs first | Onboarding, first-run, paid plans | Paywall or account wall before the user has created anything; empty product with no starter | The user can name, fill, or tweak a workspace, project, or template before the paywall. Setup succeeds in under two minutes. Starter items are editable |
| Sensible defaults | Settings, onboarding, booking, notifications | Empty timezone, units, or view on first run; paid add-ons or marketing boxes pre-checked | First run pre-selects the helpful option (timezone, recommended view, useful alerts). Every default is one click to change. Paid add-ons and marketing opt-ins start off |
| Try before signup | Public site or app with a core action | First screen is email, card, phone, or company size | Needs a decision when the product cannot run without an account. Where it can: the visitor completes the core action first, then sees signup to save the result |

## Power users

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Command palette | Roughly 10+ routes or many actions; daily-use dashboards | Look for `cmdk` or a `⌘K` / `Ctrl+K` handler | Needs a decision on small apps. Where it exists: opens on `⌘K` / `Ctrl+K`, searches routes and actions, keyboard only |
| Keyboard shortcuts with hints | Actions users repeat many times a session | `keydown` handlers; tooltips and menu items | Frequent actions have shortcuts. Menus, tooltips, and the command palette show them in `<kbd>`, with `⌘` on Mac and `Ctrl` elsewhere. Shortcuts stay quiet while focus is in an input, textarea, or `contenteditable` |
| Bulk actions | Tables or lists where users act on many rows | Rows with only per-row actions | Row checkboxes, select all, shift-click range, and an action bar showing the selected count |
| Filters in the URL | Data tables, search results | Filter state held in `useState` or a store only | Filters and sort live in search params, so reload, back, and a shared link keep them. Active filters show as chips with a clear-all |
| One data table | Two or more tables in the app | Compare table components | One table component (TanStack Table if installed) reused, so sorting, empty state, and pagination behave the same everywhere |
| Undo over confirm | Reversible destructive actions: archive, remove from list, delete to trash | `confirm()` or a confirm dialog on an action the backend can reverse | Action happens at once with a toast offering Undo for 5 to 10s; the toast has `role="status"`. The verb matches the handler: Archive hides and keeps, Remove detaches, Delete destroys. A soft delete (a `deletedAt` column) backs it; a delayed request only when the backend can't soft delete, since closing the tab inside the window loses the action. Irreversible deletes keep the confirm dialog (`launch-checklist` checks those) |
| Persistent sidebar | Dashboards with 5+ sections | The layout component | Sidebar stays across routes, marks the current item, and collapses to a drawer on mobile |
| Tier indicators | Paid plans or feature limits | Features gated by plan | Locked features stay visible, name the plan they need, and link to upgrade. The server enforces the limit too |

## Recovery

| Pattern | Applies when | How to check | Pass when |
|---|---|---|---|
| Error boundaries | Every app | `app/**/error.tsx`, `ErrorBoundary`, Expo Router `ErrorBoundary` exports | A render error shows a screen with what happened and a retry, never a blank page. Errors reach the monitoring tool |
| Form validation timing | Every form | Validation on every keystroke from the start, or only on submit; a submit button disabled until the form is valid; an error that pushes the button down | The submit button stays enabled. Pressing it on an invalid form shows what is missing and focuses the first invalid field. Validates a field on blur, then live once it has an error. Each field that can fail reserves one line for the message (`min-height: 1lh`), so leaving a field does not move the submit button. Errors sit next to the field and name the constraint plus the next step. A server error keeps everything the user typed |
| Form controls | Every form and dialog on web | `type="number"` on codes or card numbers; field text under 16px on touch; `outline: none` with no replacement; a dialog that does not restore focus; a clickable `div` used as a button | Codes and card numbers are text with the right `inputmode` and `autocomplete`. Touch field text is at least 16px so iOS does not zoom. `:focus-visible` uses an outline of at least 2px. Opening a dialog moves focus in; closing returns it to the trigger, or to the dialog itself on touch so the keyboard does not cover the panel. A URL is an `<a>`. An action is a `<button>`. A link styled as a button is still a link |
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
| View transitions | List-to-detail navigation with a shared element (a card that becomes the page header) | Route changes that cut instantly between related screens | Needs a decision. Check what the installed React and Next versions support. Without them: `document.startViewTransition` for changes on one page, `@view-transition { navigation: auto; }` between pages, the same `view-transition-name` on the element in both views. Under 300ms, and off under reduced motion. A screen that is already ready shows at once. If it is not ready, show a skeleton |
| Prefetch | Links to likely next pages | `prefetch={false}` on `Link`; static routes forced dynamic | Prefetch left on for likely next pages; marketing and docs routes render static. Outside what the router already prefetches, a `<script type="speculationrules">` prerenders same-site links with `eagerness: "moderate"`, excluding logout and any link whose GET changes data or fires analytics. On touch, start the prefetch on contact and cancel it if the finger moves. Read each excluded route; grep can't prove a GET is side-effect free |

## Rules

- "Needs a decision" is a valid status. A three-screen app has no use for a command palette or bulk actions; report the row and move on.
- Build with what's installed. Adding a package (cmdk, a bottom sheet, blurhash tooling) needs the user's yes first, with what it does and why it beats writing it by hand.
- Animation and visual details for these patterns follow `~/.claude/docs/ui.md`.
- Lists that can grow past 100 rows, first-screen lazy loading, and layout shift live in the `performance` skill and `ui.md`. Check those there.
