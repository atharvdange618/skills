---
name: ux-laws
description: Audit a React/Next.js/Tailwind codebase against the core laws of UX (Hick's, Fitts's, Jakob's, Miller's, Doherty Threshold, Von Restorff, Zeigarnik, Peak-End, Tesler's, Postel's, Pareto, loss aversion, progressive disclosure, and more) — finding places where the interaction design fights the way people actually perceive, remember, and act — then offer to fix the ones the user picks. Triggers on the /ux-laws command, and also when the user says things like "audit this for UX issues", "does this follow good UX principles", "this flow feels confusing/cluttered/slow", or asks for a usability pass on a component, page, or flow.
license: MIT
metadata:
  author: Atharv
  version: "1.3"
---

# UX Laws Audit

These laws aren't style opinions — they describe how perception, memory, and motor control actually work, and interfaces that ignore them create friction whether or not they look polished. `/remove-vibecode` catches an interface that looks generic. This catches one that looks fine but fights how people actually use it: targets too small to hit reliably, an action buried where nobody remembers to look, a flow that never signals it's done.

Same shape as `/remove-vibecode`: find concrete instances, show the user, fix only what's approved. Some of these laws reduce to a grep (target sizes, missing loading states). Others need you to actually read the component and judge the structure (is this list chunked, does this flow have a real ending) — say so plainly rather than forcing everything into a regex.

## Workflow

1. **Scan.** Work through the table below against the project (or the specific component/flow the user points at). Skip `node_modules`, `.next`, `dist`, `build`. Not every law applies everywhere — a settings page has no "peak" moment to design, and that's fine, skip it rather than manufacturing a finding.
2. **Report.** Print a checklist grouped by category (Grouping & Perception, Interaction & Motor, Memory & Attention, Familiarity & Trust, Complexity & Priority). For each violation found: which law, file:line or component name, and a one-line note on the actual friction it causes — not just "violates Hick's law" but what a user does wrong because of it.
3. **Ask.** Before editing, confirm scope: all findings, a subset, or report-only. Same reasoning as `/remove-vibecode` — this is a project-wide pass, treat it like any other bulk change.
4. **Fix.** Apply only approved items. These are structural/interaction fixes, not restyles — don't let a UX fix turn into an unrelated visual redesign of the component.
5. **Verify.** Run the dev server (the project's normal start command) and actually click through the changed flow. A target-size fix or a chunking fix is easy to get subtly wrong without seeing it rendered and interacting with it — these are interaction laws, reading the diff isn't enough.

## Law reference

### Grouping & perception (Gestalt principles)

| Law | How to check | What it actually causes | What fixes it |
|---|---|---|---|
| Law of Proximity | Compare `gap-`/`space-y-`/`mb-` values between a form label and its input vs. between one field group and the next. Settings and list rows split only by a hairline, with the same space on both sides, count too | If related and unrelated elements sit at the same distance, users can't tell which label belongs to which field without reading carefully | Related items closer together, unrelated items further apart — the whitespace itself should communicate the grouping. Put more space above a heading than below it, so the heading binds to the content under it |
| Law of Similarity | Look for elements with the same role (all primary actions, all destructive actions, all nav items) styled inconsistently, or unrelated elements that happen to share a style | Users infer "these behave the same" from how things look — a styling mismatch either hides a real relationship or implies a false one | Same visual treatment for same-role elements, distinct treatment when the role actually differs |
| Law of Uniform Connectedness | Check whether a bounding box, shared background, or divider line groups elements that are actually related, or whether one accidentally spans unrelated ones | A shared border or background reads as "these go together" more strongly than proximity alone — misapplied, it groups the wrong things | Wrap actually-related elements in a shared visual container; don't let borders/backgrounds span groups that aren't related |
| Law of Prägnanz | Read the section for visual clutter — too many competing shapes, colors, or weights doing the same job | People resolve ambiguous or busy layouts into the simplest shape they can, which may not be the one intended | Reduce competing elements until the intended structure is also the simplest reading of the layout |
| Von Restorff Effect | Check if the primary action in a group uses the same button variant/color/weight as every secondary action around it; count how many badges, banners, and buttons all use the accent color | If everything has equal visual weight, nothing gets remembered or noticed first — including the one action that matters most | Give the one action that should stand out a genuinely distinct treatment. Limit each view to one standout. Keep neighbor actions and cards quiet |

### Interaction & motor

| Law | How to check | What it actually causes | What fixes it |
|---|---|---|---|
| Fitts's Law | Grep clickable elements sized under ~40-44px (`h-6 w-6`, `size-4`, `p-1` icon buttons with `onClick`), especially ones used often or on mobile. Check whether a small icon's hit area is only as big as the icon | Small or far targets take measurably longer to hit accurately and produce more mis-clicks, worse on touch | Size frequently-used or high-consequence targets at least ~40px, and place them where the eye already is after the preceding step. Keep a small icon small and enlarge only the hit area with padding. Neighboring hit areas must not overlap |
| Minimize Target Distance | Check where a new/next action appears relative to where the user's attention just was — e.g. does "Save" sit near the fields just edited, does a newly added item appear where the "Add" button is | Long travel between "where I just acted" and "what I do next" adds friction and breaks flow, even if both targets are individually easy to hit | Place the next likely action physically close to the last one, not just logically next in a flow |
| Doherty Threshold | Grep async handlers (`onClick` calling `fetch`/mutations) that change nothing on press; buttons with no pressed state; waits over ~1s with no progress | Below ~100ms the result feels caused by the tap; past ~1s with no cue, users assume the click missed and tap again | Show a pressed state within 100ms. An optimistic UI update counts as that cue. Show a spinner or progress only after about 1s, so a fast request stays quiet |
| Postel's Law | Grep strict input validators/regex (email, phone, whitespace-sensitive matches) that reject reasonable variants instead of normalizing them | Rejecting a validly-intentioned input (extra space, different phone format, mixed case) pushes the cost of the system's rigidity onto the user | Accept a wider range of reasonable input and normalize it internally; keep what you send/store strict, keep what you accept forgiving |

### Memory & attention

| Law | How to check | What it actually causes | What fixes it |
|---|---|---|---|
| Miller's Law | Count flat, ungrouped options in a nav, dropdown, or form (no sections, fieldsets, or visual chunking) | Once a flat list runs past roughly 7±2 items, people stop reliably holding all of it in working memory | Chunk into labeled groups of a handful of items each, rather than one long flat list |
| Serial Position Effect | Check where the most important item sits in a nav/menu/list — start, middle, or end | People recall and notice items at the start and end of a sequence far better than the middle | Put the item that most needs attention first or last, not buried in the middle of a long list |
| Zeigarnik Effect | Check multi-step flows (onboarding, checkout, wizards) for a progress indicator, remaining work, and dangling incomplete states with no nudge back to them | Unfinished tasks stick in memory and create low-grade anxiety, but only if the user can tell the task is unfinished in the first place | Show explicit progress (step X of Y, a completion bar) and the remaining work ("1 step left"). Keep the checklist visible until the user finishes or dismisses it. Surface a way back to unfinished tasks. Count only real completed work; a bar that starts part-full with nothing done fails this row |
| Peak-End Rule | Check what happens at the end of a key flow (checkout, signup, a completed action), and also on error, cancel, and receipt screens — plain redirect, bare "Success", or an actual designed moment | People judge an entire experience mostly by its most intense point and how it ends, not the average of every step | Give completion of an important flow an actual moment (confirmation, a concrete next step, something more than a toast). Give errors, cancellation, and receipts the same care as the happy path |

### Familiarity & trust

| Law | How to check | What it actually causes | What fixes it |
|---|---|---|---|
| Jakob's Law | Check for conventions broken without reason: logo not linking home, a hamburger icon that isn't a menu, non-standard icon meanings, cart/save/search icons used for something else, a clickable `div` used as a button or a link | Users bring expectations from every other product they've used; violating them without a clear reason costs recognition speed and trust | Match the convention unless there's a specific reason not to — novelty here is rarely the goal. A URL is a link. An action is a button. A link that looks like a button still opens in a new tab |
| Cognitive fluency | Read buttons, pricing, checkout notices, and error messages for jargon, stacked clauses, or clever labels | Hard-to-read copy feels risky, even when the facts are the same | Write plain, one-sentence labels. Put the price, the action, and any limit in words a new user can read once |
| Aesthetic-Usability Effect | Look for the two failure directions: a genuinely functional but visually rough component losing user trust for no functional reason, and the opposite — heavy polish on something that's actually still hard to use | People perceive more attractive designs as more usable even when the underlying usability hasn't changed — this can hide real problems as easily as it can cost unearned trust | Don't let polish substitute for an actual usability fix, and don't leave a functionally solid component looking rough enough that people distrust it before they use it |
| Loss aversion | Find unsaved-work exits, trial or streak expiry, and destructive flows. Read the warning copy | People work harder to keep something they already have than to gain the same thing | Warn before real progress, files, or paid time is lost, and offer one action to keep it. The warning names the real thing at risk. Copy that invents a loss, or uses fake urgency, fails this row |

### Complexity & priority

| Law | How to check | What it actually causes | What fixes it |
|---|---|---|---|
| Hick's Law | Count the choices presented at one decision point (nav items, filter options, a dropdown's option count). Check whether one primary action is visually obvious | More options at a single decision point means measurably longer to decide, not just more to scroll through | One obvious next step per screen. Curate 3 or 4 picks when the catalog is large, and keep the full list behind Browse all. Move secondary actions into a menu |
| Progressive disclosure | Settings, checkout, and long forms: count fields shown at once, and check whether core fields sit behind Advanced or a nested menu | A wall of every option overwhelms beginners; hiding a required control makes the task impossible | Show the fields most people need. Put rare and power-user controls under Advanced, closed by default. Core fields stay visible |
| Tesler's Law | Check whether the app is asking the user to manually provide/configure something the system could reasonably infer or default | Every system has an irreducible amount of complexity — the only choice is whether the system absorbs it or the user does | Push complexity into sensible defaults and inference where possible; only surface configuration for things that genuinely need a user decision |
| Parkinson's Law | Look for flows with more steps than the task needs, artificial delays (padded animation/spinner time on an action that's actually fast), or progress steps that do not match real work | A task expands to fill whatever time or steps are allotted to it — padding either one doesn't add value, just wait | Cut steps down to what the task actually requires; don't let an animation or confirmation step outlast the operation it's covering for. A wait shows only real work |
| Occam's Razor | Look for a simple task solved with an elaborate flow — extra settings, extra steps, extra intermediate screens | The most complicated solution to a task is rarely the best one, and the extra surface area is extra places to get confused or make mistakes | Solve the task with the simplest flow that still fully handles it — cut steps/options that exist for edge cases most users never hit |
| Pareto Principle | Check whether the actions people use constantly are one or two taps away vs. buried in an overflow menu, while rarely-used features get prime placement | Roughly 80% of usage concentrates on a small fraction of features; burying that fraction to make room for everything else costs the majority of real usage | Give the small set of high-frequency actions the most prominent, fastest-to-reach placement; secondary features can live behind a menu. Label curated picks by who they are for when a shortlist replaces a long grid |

Flag anything else you notice that's a clear instance of one of these laws even if it doesn't match a listed grep pattern exactly — the "how to check" column is a starting point for finding real instances, not the full definition of the violation.
