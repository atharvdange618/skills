---
name: remove-vibecode
description: Audit a React/Next.js/Tailwind codebase for generic "AI-vibecoded" UI patterns — the visual and copy tells that make an app look like every other AI-generated product instead of something someone actually designed — then offer to fix the ones the user picks. Triggers on the /remove-vibecode command, and also when the user says things like "this looks AI-generated", "make this feel less generic", "remove the vibecoded feel", "this looks like every other SaaS landing page", or asks for a pass to make a UI look more designed/intentional.
license: MIT
metadata:
  author: Atharv
  version: "1.1"
---

# Remove Vibecode

Every AI coding tool converges on the same visual defaults because they're the path of least resistance: the first gradient Tailwind's docs show you, the first shadcn component left untouched, the first Framer Motion snippet on the internet. None of these are wrong in isolation. The tell is when a project has five or six of them stacked together — that's when it reads as generated rather than designed.

This skill is a grep-driven audit, not a vibe check. Every pattern below has a concrete signature you can search for in a Tailwind/React codebase. Find it, count it, show the user, then fix only what they ask for.

## Workflow

1. **Scan.** Work through the pattern table below with Grep. Search the whole project (skip `node_modules`, `.next`, `dist`, `build`). Not every pattern applies to every project — a dashboard won't have a hero section, that's fine, skip what doesn't apply rather than forcing a match.
2. **Report.** Print a checklist grouped by category (Color & Surface, Typography, Layout & Components, Motion & Interaction, Copy). For each pattern found: name, file:line hits (a few examples, not an exhaustive dump if there are dozens), and a one-line note on why it reads as generic here specifically. Patterns with zero hits don't need a line — this is a report of what's actually there, not a recitation of the full checklist.
3. **Ask.** Before touching anything, ask the user which findings to fix: all of them, a subset, or none (report-only). This is a scan across the whole project — treat it like any other bulk edit and confirm scope first, same as you would before a repo-wide refactor.
4. **Fix.** For each approved item, make the specific change (see "what actually fixes it" per pattern below — these are directions, not copy-paste snippets, because the right specific color/spacing/copy depends on the project). Keep edits surgical: touch only the flagged lines, don't restyle components nobody flagged.
5. **Verify.** If there's a dev server, start it with the project's normal command and glance at the changed screens — a contrast fix or spacing fix is easy to get subtly wrong without looking at it rendered. If no easy way to run it, say so and let the user check.

## Pattern reference

### Color & surface

| Pattern | Grep for | Why it's a tell | What actually fixes it |
|---|---|---|---|
| Purple-to-blue gradient | `bg-gradient-to-\w+.*(purple\|violet).*(blue\|indigo)`, or the reverse order | It's the literal first example in every gradient tutorial and every AI tool's training data | Pick a color relationship that comes from the product's actual brand, not a default. If unsure what to use, ask rather than substitute a different two-stop gradient — that's the same tell in a different hue |
| Gradient hero text | `bg-clip-text text-transparent bg-gradient` on heading elements | Draws attention to itself instead of the words; almost never improves readability | Solid color at strong contrast. Save gradient text for a single small accent if at all |
| Colored border cards | `border-2? border-(purple\|blue\|pink\|indigo\|violet)-\d00` on card/panel components, especially repeated across a grid of feature cards | Every card gets a different bright border because there was no actual reason to differentiate them | One consistent border treatment (or none, using elevation/spacing instead) unless the color is carrying real meaning (status, category) |
| Glassmorphism cards | `backdrop-blur-\w+` combined with `bg-white/\d+` or `bg-black/\d+` | Looks striking in isolation, muddy over real content, and shows up on cards that have nothing behind them to blur | Only justified when there's actually something worth blurring behind the card (an image, a busy background). Otherwise a plain surface with a border or shadow reads more intentional |
| Low-contrast dark mode | `dark:text-(gray\|slate\|zinc)-(400\|500)` paired with `dark:bg-(gray\|slate\|zinc)-(900\|950)` or `dark:bg-black` in the same component | Passes a glance in the editor's light preview, fails WCAG AA in an actual dark room | Check the actual contrast ratio (4.5:1 body text minimum) and move the text shade lighter, don't just eyeball it |
| Grain over a gradient | An SVG noise filter or `noise.png`/`grain.png` overlay `<div>` layered on top of a gradient background | Became the default way to make a flat gradient look "premium" around 2023, now instantly recognizable as that fix | If the gradient needs texture to not look cheap, the gradient is the problem — change the gradient, don't paper over it |
| Shadow/radius overkill | `shadow-2xl` and `rounded-3xl` (or `rounded-full` on rectangular containers) stacked on ordinary cards, buttons, and inputs everywhere | Everything gets equally maximal treatment, so nothing stands out and depth cues stop meaning anything | Reserve heavy shadow/radius for the one or two elements that should actually float above the page (modals, popovers). Base UI gets modest values |

### Typography

| Pattern | Grep for | Why it's a tell | What actually fixes it |
|---|---|---|---|
| Inter font everywhere | `next/font/google` importing `Inter` with no second font, or `font-sans` as the only font utility used in the project | Inter is a genuinely good default, but using it for headings, body, and UI with zero contrast is the single most common signature of an untouched scaffold | Add one deliberate typographic contrast: a distinct weight/size scale for headings, or a second face used sparingly, not just because it's a default |
| Space Grotesk + Instrument Serif | Both `Space_Grotesk` and `Instrument_Serif` imported from `next/font/google` in the same project | This exact pairing became its own cliché as the "designed" alternative to Inter — swapping one default combo for another isn't a fix | Choose a pairing based on the product's actual tone, not because it's the second-most-common AI-generated combo |
| Serif italic accents | `italic` class on a single `<span>` inside an otherwise sans-serif heading | Copied from a specific popular landing-page template; on a project with no other serif usage it looks like a leftover, not a choice | Either commit to a real serif presence in the type system, or drop the one-off italic word — a single accent with no system behind it reads as decoration |
| Decorative monospace | `font-mono` on headings, nav labels, buttons, or marketing copy (anything that isn't code, an ID, a key, or a number) | Mono became shorthand for "developer tool" aesthetic, so it lands on labels with no technical content | Keep mono for code, IDs, and numbers read digit by digit. Everything else goes back to the text face |
| Unbalanced headline wraps | `<h1>`–`<h3>` or heading components without `text-balance` (or `text-wrap: balance` in CSS), then check the rendered hero for a one-word last line | A lone word on the last line reads as unset type, the kind a designer fixes and a generator never looks at | Add `text-balance` to headings; for a stubborn hero line, rewrite the copy rather than force a `<br>` that breaks at other widths |
| Emoji headings | An emoji character (`[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}]`) inside `<h1>`–`<h6>` or a heading component's children | Emoji-as-icon in prose UI reads as unedited AI output more than almost anything else on this list | If it needs an icon, use an actual icon component sized and colored to match the type system. If it doesn't need one, remove it |

### Layout & components

| Pattern | Grep for | Why it's a tell | What actually fixes it |
|---|---|---|---|
| 3 icon boxes in a row | A `grid-cols-3` (or `md:grid-cols-3`) section where each cell repeats icon + short heading + one-sentence paragraph | The default shape every AI tool reaches for to fill a "features" section, regardless of whether the content actually splits into three equal parts | Let the number of items match the actual content — two detailed points beat three padded-out ones. Vary the layout (asymmetric, alternating image/text) if the section deserves the space |
| Badge above the headline | A small pill (`rounded-full` + `text-xs`) containing something like "New", "✨ Introducing", or a version tag, sitting directly above an `<h1>` | Copied wholesale from a specific handful of popular SaaS landing pages, present whether or not there's actually news to announce | Only keep it if there's a real, current thing being announced. Otherwise it's decorative noise above the one line that matters most |
| Filler badges and redundant labels | Pills reading "Popular", "Beta", "AI-powered", "Fast" on cards or nav with nothing behind them; eyebrow labels (`uppercase tracking-wide text-xs`) that repeat the heading under them ("Features" above "Our features") | Each label says something the layout or heading already says, so the eye spends a beat and gets nothing | Delete the label. Keep a badge only when it carries state the user acts on (plan tier, beta that behaves differently, count) |
| Mixed icon sets | More than one icon library imported (`lucide-react`, `@heroicons/react`, `react-icons`, inline `<svg>` with a different `strokeWidth`) across sibling components | Different stroke weights and corner styles next to each other read as assembled from snippets | One library, one stroke width, one size scale. Replace the outliers rather than restyling the majority |
| No primary CTA | Hero or pricing section with two or more buttons of the same variant (same `bg-`, same size) side by side | When every button looks equal, none of them is the action; the user has to read both to choose | One filled primary button; the rest go secondary (outline or text link) |
| Decorative embellishments | `Sparkles` icons, blurred glow blobs (`blur-3xl` on an absolutely positioned colored `<div>`), ornamental dividers, floating dots or orbs behind sections | Added to fill space and signal "polish", with no link to what the product does | Delete them. If the section looks empty after, the section needs real content (a product shot, data), not ornament |
| Lucide icons everywhere | `from "lucide-react"` imported in a large fraction of components, especially decorative icons in front of every list item or nav label | Lucide is fine — the tell is icon-in-front-of-everything with no thought to whether the icon adds information | Icons should clarify or speed up recognition (nav, status, actions). Decorative icons in front of plain list text usually just add visual noise |
| Untouched shadcn UI | `components/ui/` present, `tailwind.config` has an empty or near-default `theme.extend`, and `globals.css` still has shadcn's default `--primary`/`--radius` CSS variables unchanged | shadcn is a starting point, not a finished design system — shipping it with zero token changes means the product looks like the shadcn demo site | Set the actual brand colors, radius, and font in the CSS variables shadcn generates. Even small deviations (radius, one accent hue) break the "is this the shadcn demo" read |
| Giant empty hero | `min-h-screen` (or `h-screen`) on the hero section containing only a heading, one line of subtext, and two buttons, with no product screenshot, diagram, or real content | Fills the viewport with whitespace because there was nothing else to put there yet | Either add something concrete (a real product shot, a live demo, actual data) or shrink the hero to the space its content earns |
| Loading skeletons everywhere | `animate-pulse` on generic gray blocks that don't match the shape of the content they're standing in for | Copy-pasted as a blanket loading state rather than shaped to the actual layout underneath | Match the skeleton's shape (line count, card layout) to the real content, or skip skeletons for anything that loads fast enough not to need one |
| Inconsistent spacing | Sample padding/margin/gap utilities (`p-`, `px-`, `py-`, `m-`, `gap-`) across a handful of sibling components and compare the numbers used | Random-looking mix of `p-4`, `p-5`, `p-6`, `p-7` on visually similar elements means there's no actual spacing scale being followed | Pick a small scale (commonly 4/8/12/16/24/32/48/64) and snap existing values onto it — don't invent new arbitrary values while fixing this |

### Motion & interaction

| Pattern | Grep for | Why it's a tell | What actually fixes it |
|---|---|---|---|
| Fade-in on scroll, everywhere | `whileInView` (Framer Motion) or an `IntersectionObserver` toggling opacity, repeated on nearly every section of a page | Applied uniformly regardless of whether the reveal means anything, so by the third section it reads as friction, not delight | Reserve scroll reveals for content where the timing actually helps (a sequence, a reveal that supports the point). Most sections can just be there |
| Cursor-following beam/spotlight | A `mousemove` listener driving the position of a gradient or radial-gradient `<div>` | A specific, recognizable effect lifted from a handful of popular dev-tool landing pages, usually with no relationship to the content under it | Only worth keeping if it's doing real work (revealing something, guiding attention to an actual interactive area). Otherwise it's a signature effect with the content stripped out |
| Buttons that only fade on hover | `hover:opacity-\d+` as the sole hover treatment on primary buttons, with no color, shadow, or scale change | The laziest possible hover state — technically interactive, communicates nothing | A hover state should say something (color shift toward the action's intent, subtle lift, border change), not just "the mouse is here" |

### Copy

| Pattern | Grep for | Why it's a tell | What actually fixes it |
|---|---|---|---|
| Em dashes everywhere | `—` in `.tsx`/`.mdx`/copy files | Extremely common in LLM-generated prose; a page with several is a strong tell the copy was never edited by a human pass | Rewrite as two sentences, or use a comma/colon depending on what the sentence needs |
| Generic buzzword copy | Case-insensitive: `seamless`, `cutting-edge`, `unlock`, `elevate`, `supercharge`, `revolutionize`, `game-chang`, `next-level`, `effortless(ly)` | Says nothing concrete about what the product does; interchangeable with any other product's copy | Replace with a specific claim: what it actually does, for whom, with what number attached if there is one. If the sentence works with a competitor's name swapped in, it needs a rewrite |
| Vague headlines | Read every `<h1>` and section `<h2>`: "Build faster", "The future of X", "Everything you need", "Work smarter" | A headline that fits any product tells the reader nothing about this one | Name the specific thing: what it does, for whom, or a number. Swap test: if a competitor could use the line unchanged, rewrite it |
| Redundant AI-generated comments | Comments that restate the line below them (`// this is a button component`, `// increment the counter`) | Adds noise without adding information a reader couldn't get from the code itself | Delete them. Keep a comment only where it explains something the code can't (a workaround, a non-obvious constraint) |

Feel free to flag additional patterns you notice that aren't on this list — the categories above are a starting point, not the ceiling. If you spot a repeated, genuinely generic pattern that isn't listed, call it out with the same file:line + why + fix structure.
