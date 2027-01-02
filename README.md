# skills

[![skills.sh](https://skills.sh/b/atharvdange618/skills)](https://skills.sh/atharvdange618/skills)

Agent skills I use for code audits, product decisions, SaaS growth, technical writing, and video editing. They work in Claude Code, OpenCode, Codex, Cursor, and any other agent the `skills` CLI supports.

## Install

```bash
npx skills add atharvdange618/skills
```

Install a single skill:

```bash
npx skills add atharvdange618/skills --skill ux-laws
```

Or install the whole set as a Claude Code plugin:

```bash
claude plugin marketplace add atharvdange618/skills
claude plugin install atharv-skills@atharvdange
```

Plugin skills are prefixed with the plugin name, so `/ux-laws` becomes `/atharv-skills:ux-laws`. The `npx skills` route keeps the bare names.

## Skills

| Skill | What it does |
|---|---|
| `app-patterns` | Audits how an app behaves: optimistic updates, caching, autosave, debounce, undo, uploads, streaming, pending navigation, background jobs, onboarding, defaults, forms, dialogs, command palette, shortcuts, bulk actions, filters, error recovery, mobile sheets, safe areas, OTP autofill. |
| `delete-comment` | Categorises every code comment as Tautology, Excuse, Stale, Decision Record, or Constraint, deletes the noise, moves decisions into ADRs, and offers a type, test, or lint in place of a constraint comment. |
| `launch-checklist` | Pre-launch audit covering legal pages, 404s, analytics, forms, secrets, security headers, error monitoring, proof and pricing honesty, security checks that switch on by feature, and for Expo whether a change can ship as an OTA or needs a new store binary, plus App Store and Play submit checks such as demo login, privacy labels, account deletion, and store billing. |
| `perf-review` | Profiling-first runtime performance audit. Finds the slowest spots and classifies each against cache, data structure, async and data-oriented patterns before changing anything. |
| `pr-audit` | Reviews a GitHub PR end to end: spec and standards, over-engineering, and conventions-doc passes, deduped, ranked P0 to P2, and posted as one review with inline comments. Every finding needs proof. The review also names the one fact the change is safe because of, and proves it by running code when it can. |
| `product-judgment` | Helps decide what to build or cut, prioritize a backlog or a week, check an idea or strategy, run a pre-mortem and find why a project keeps slipping, drawn from Shreyas Doshi's writing and talks. |
| `project-docs` | Generates or refreshes a project's `docs/` folder: architecture, system design, database design, tech stack, product docs, a decisions log backfilled from git history, and personal project learnings. |
| `remove-vibecode` | Finds the visual, type, and copy tells that make a React, Next.js, Tailwind, or React Native/Expo app look AI-generated, then fixes the ones you pick. |
| `repo-status` | Read-only status report built from recent and open PRs, open issues, roadmap files and context notes, ranked into next steps. |
| `saas-growth` | Finds the weakest term in a SaaS product's revenue and recommends changes to pricing, plans, trial email, churn or acquisition, drawn from Patrick McKenzie's essays. |
| `technical-content-writer` | Writes technical blog posts, project docs, and READMEs, with guidance for diagrams and illustrated explainers. |
| `ux-laws` | Audits a React, Next.js or Tailwind codebase against core UX laws, including choice, progress, trust, and plain language, and offers to fix the violations you pick. |
| `video-edit-grammar` | Picks and applies 20 editing techniques for cuts, movement, sound, and look: J-cut, L-cut, match cut, jump cut, punch-in, speed ramp, masking, and the rest. |

The audit skills find, report, ask, and only then edit. They leave code unchanged until you approve. `video-edit-grammar` chooses the cut, then builds it with the stack already in use.

## Dependencies

Every skill runs on its own. A few call other skills when they are installed and skip that pass when they are not:

- `launch-checklist` delegates to `seo`, `web-quality-audit` and an accessibility audit skill when installed. Otherwise it checks those areas itself or marks them "not checked".
- `pr-audit`'s over-engineering pass is defined inside the skill. The `ponytail` label is just the pass name, and no extra plugin is needed.
- `app-patterns` mentions `remove-vibecode` and `ux-laws` as sibling audits. All three ship in this repo.
- `video-edit-grammar` hands render and assets to `hyperframes`, `media-use`, or `famous-reel-editor` when those are installed. Otherwise it uses ffmpeg.

## Notes

`repo-status` sets `model: haiku` and `context: fork` in its frontmatter. Both are Claude Code fields. Other agents ignore them. Delete those two lines if you would rather have the skill run on your default model.

`.claude-plugin/plugin.json` has no `version` field on purpose. Without one, Claude Code tracks the plugin by commit SHA, so every push reaches plugin users without a manual bump. Add a semver `version` if you ever submit the plugin to a directory.

## Author

Atharv Dange ([GitHub](https://github.com/atharvdange618), [X](https://x.com/atharvdangedev))

## License

MIT
