---
name: project-docs
description: Generate or refresh a project's docs/ folder (architecture, system design, database design, tech stack, product documentation, a decisions log backfilled from git history, and personal project learnings) from the codebase, notes, and git log. Use whenever the user asks to document a codebase or project, create or update project docs, backfill decisions from git history, capture project learnings, or wrap up a project with documentation, even when they do not name the files. Triggers on /project-docs and on phrases like "document this project", "write docs for this repo", "create the docs folder", "backfill decisions".
license: MIT
metadata:
  author: Atharv
  version: "1.3"
---

# Project Docs

Build the docs a future reader needs: what the product is, how the code fits together, how it runs in production, what the data looks like, which versions are pinned, why past calls were made, and (personal projects only) what the project taught its author. The reference layout is the `docs/` folder in [Tabi](https://github.com/atharvdange618/Tabi). Read `references/templates.md` before writing any file; it carries the exact heading skeleton per file.

Create `docs/` at the repo root when it does not exist. Leave every file uncommitted. Never commit, push, open a PR, or delete a user file as part of this skill.

## Ground rules

- **Evidence only.** Every claim traces to code, config, a note, or a git commit. Versions come from manifests and lockfiles, never from memory. Where no source states a reason, write that the reason is not recorded. Where a fact cannot be found, leave the section out or say it could not be found. Never fill a section from general knowledge about a framework.
- **Preserve mode on reruns.** When any of the seven files already exist, read them first. Fix stale facts against the code, keep hand-written prose (learnings, decision entries, anything clearly written by a person) intact, and append what is new. A rerun never deletes hand-written content. If a fact changed and the old text was hand-written, correct the fact and note the change in your report.
- **Style matches the reference docs.** Title line, then `> Last updated: YYYY-MM-DD.` plus one line saying what the file covers. Tables for versions, fields, indexes, and middleware order. Mermaid diagrams where they help (topology, request lifecycle, ER diagram). Trade-offs stated plainly as "Trade-off accepted:". Short sentences, active voice, no em dashes, no filler, one long line per paragraph. Numbers appear once in a home file and are linked from the others, so copies cannot drift. Name the real file, flag, and command.
- **Topology stays Mermaid.** Draw `system-design.md` topology from the repo: manifests, deploy and infra config, CI, and `.env.example` names. Never invent a service those sources do not name. List services you found and left out. A logo architecture picture is a different job. Use `stack-diagram` for that only when the skill is installed and the user asked for a logo diagram. Docs keep the Mermaid diagram either way.
- **One file, one job.** `documentation.md` tells a reader how to run and use the product. `architecture.md` and `system-design.md` explain how the parts fit. `tech-stack.md` and `database-design.md` are lookup. `decisions.md` records why a call was made, cited from git or a note. Do not mix a tutorial into a reference table, or a design essay into a field list.
- **Secrets stay out.** Environment variable names are fine. Values never enter the docs. Do not read `.env` files for content; `.env.example` gives the names. Flag any secret-looking material found in notes instead of copying it.

## 1. Survey

Run independent reads in parallel. Skip a source that does not exist and note the skip for your report. The survey is done when every source below is checked or recorded missing.

- **Repo basics**: `git rev-parse --show-toplevel`, current branch, `git status -sb`, `git remote -v`, `git log --format='%an' | sort | uniq -c | sort -rn` for authorship, latest tag if any. Note a dirty tree; docs work still proceeds on the working tree, but uncommitted hand edits in existing docs get preserved, not overwritten. Check whether `docs/` is gitignored (`git check-ignore docs` or read `.gitignore`); an ignored folder means generated files will not be tracked until the rule changes.
- **Manifests and config**: every `package.json`, lockfile, `tsconfig*.json`, framework config, `compose.yaml` / `docker-compose*`, `Dockerfile*`, ORM config and migrations folder, CI workflows under `.github/workflows/`, toolchain or lint config. For a monorepo, map the workspaces first and treat each workspace as a unit in later steps.
- **Existing words**: `README*`, `AGENTS.md`, `CLAUDE.md`, everything under `docs/` and `notes/`, root `plan.md`, `ROADMAP*`, `TODO*`, `CHANGELOG*`, any `adr/` or `adrs/` folder, any root or nested `decisions.md` / `DECISIONS.md`, `.claude/` files inside the repo, and handoff notes. If `~/.claude/memory/*.md` exists, also grep it for the repo name; dated lines there often hold decisions and next steps that never reached the repo. Skip it silently when the folder doesn't exist.
- **Code shape**: top level directories, entry points, route registration, service or data layer equivalents, model or schema definitions, test folders and test config. Read structure, not whole files, except where a section needs a fact (middleware order, index definitions, cascade order).
- **Git history**: `git log --oneline` for shape, then the decision mining in step 3. Note the first commit date and total commit count; both bound the backfill.

## 2. Decide scope

- **Personal or not.** `project-learnings.md` is for personal projects only. Call the repo personal when the GitHub remote owner is the same account as the local git author (`git config user.name` or `gh api user`) and that person is the sole or dominant author in the git log. When collaborators are present on a repo owned by that person, or the remote belongs to a client or employer, stop and ask whether the repo counts as personal before creating that file. No remote at all: ask. A client or team repo gets the other six files and no learnings file.
- **Thin repos.** A library, CLI, or single-file project still gets the files, but sections with no content say why in one line instead of carrying invented material. No database means the database file documents state, files, and caches, or states plainly that there is no database.
- **Existing docs under other names.** A root `ARCHITECTURE.md` or `notes/DECISIONS.md` folds into `docs/` per step 5. Originals stay where they are. Nothing is renamed or deleted.

## 3. Backfill decisions from git history

`docs/decisions.md` uses the format in `references/templates.md`. Mine in this order: existing decision files first, then commit bodies, then merged PR titles and bodies via `gh` when a GitHub remote exists, then commit subjects with their diffs for the decision-shaped ones.

- Pull the log with `git log --reverse --format='%H%x09%ad%x09%s%x09%b%x1e' --date=short`. On a long history, scan subjects first and read full bodies only for commits that encode a choice: breaking changes, reverts, major dependency swaps, architecture or infra changes, auth and data model changes, and any commit whose body argues a trade-off. Skip pure chore, test, formatting, and typo commits unless one carries a recorded reason.
- A decision is a choice that is expensive to reverse or whose reason is not obvious from the code. One entry per call, dated by its commit, with the short SHAs cited in the Date line.
- Work forward in time. When a later commit reverses an earlier call, the old entry stays and gains `Superseded by D-0NN`; the new call is its own entry. Never renumber, never edit a past entry's decision text. Updates that refine a call go in as an `Update, <date>.` paragraph inside the entry, as shown in the templates.
- When nobody recorded a date or a reason, the entry says so. Context and Decision can come from the diff and subject; Rejected gets "Not recorded." Consequences must be observable in the current code, not speculation.
- Consolidate: entries from an existing `notes/DECISIONS.md`, root `decisions.md`, or `docs/adr/*` move into `docs/decisions.md`. Keep the original D-number when it is free; when two files both used `D-001`, renumber the later file's entries and say so in the consolidation note at the top of the file, which lists each source file and the date of the merge. Originals are left untouched.
- On a rerun, find the highest D-number and the latest entry date, mine only commits after that date, and append. The backfill is done when every decision-shaped commit maps to an entry or to a line in your report saying why it was skipped.

## 4. Write the files

Write in this order so facts lock before prose depends on them: `tech-stack.md`, `database-design.md`, `architecture.md`, `system-design.md`, `documentation.md`, `decisions.md`, `project-learnings.md` (personal only). Read `references/templates.md` first and follow its skeletons. Omit sections for platforms the repo does not have (no mobile section in a web-only repo, no client section in a pure library).

- **tech-stack.md**: one table per platform with Technology, Version, Role. Versions are the resolved versions from lockfiles where readable, else the manifest entry. Add tooling and testing, infrastructure and external services, shared code across packages, and a design system section only when tokens, fonts, or colors actually live in the code.
- **database-design.md**: real collection or table names from the models, an ER diagram, then one section per entity with a fields table (Field, Type, Required, Default, Notes), an indexes table with the rationale for each index, and design decisions or invariants enforced in code. Cover delete behaviour, cascades, timestamps, and increments in cross-cutting concerns, and end with a query access patterns table mapping each hot query to its index. SQL repos: columns, constraints, foreign keys, and migrations take the same tables.
- **architecture.md**: what lives inside the deployable units. Layered structure with the rules each layer obeys, the request lifecycle in the real middleware or pipeline order, state domains on the client and what each tool owns, error handling, consistency mechanics such as transactions, and the security model as implemented (authentication flow, authorization layers, validation). Walk real callers. Technology trade-offs belong here when a note, decision, or code comment records them, each ending with the trade-off accepted. Where no source states a reason, say the reason is not recorded.
- **system-design.md**: the units themselves and the world around them. Deployable units table, Mermaid topology diagram drawn from the repo, routing and proxying as configured, external services with the trust boundary and failure behaviour for each, local development stack, environment separation by variable name, scaling limits and what breaks first as read from the code (polling intervals, TTLs, caps, queues), reliability mechanics (retries, fallbacks, idempotency, backups when present), the deployment pipeline as configured, and cost only when a note states it. Name every service the manifests, deploy config, CI, or `.env.example` show, or list it as left out.
- **documentation.md**: the product-facing file, written for a reader who has not opened the code. What the product is and the problem it removes, one subsection per core feature that exists in routes or UI today, a short architecture and database summary with links to the dedicated files, the security summary, and running locally with the exact commands from the README or scripts. Roadmap promises are not features.
- **project-learnings.md**: personal repos only, per step 2. Narrative entries, each grounded in a recorded event: a bug, a revert, a painful refactor, a migration, or a note the author wrote at the time. Title, then what happened, what it cost, and the rule the author now follows. End with "What would be done differently" only when a source says it. No invented reflections, no feelings the sources do not state.

## 5. Cross-check

The docs are done when all of these hold:

- Every file, directory, version, route, index, and collection named in the docs exists in the survey findings. Counts (collections, test files, tools, routes) agree across files because each number lives in one home file.
- The request lifecycle order matches the code. The database field and index tables match the schemas, including defaults and enums.
- Decisions are chronological, D-numbers are unbroken from D-001, every entry cites a SHA or a source file, and superseded chains resolve.
- No environment values, tokens, or customer data appear anywhere. Variable names only.
- `Last updated` is bumped on files that changed and untouched on files that did not. No em dashes. Markdown prose is not hard-wrapped.
- The diff against any pre-existing docs removes stale facts only. Hand-written prose survives; `git diff docs/` shows no unexplained deletions.
- When `docs/` is gitignored (found in the survey), the cross-check records which rule ignores it, so the report can name it. The skill never edits `.gitignore` on its own; changing the rule is the user's call.

When the repo formats Markdown (Prettier or the toolchain), format only the docs files this run touched. Never run a repo-wide format.

## 6. Report

Short plain sentences. List each file created or updated with a one-line note on what it holds, the decisions backfilled (count and date range), whether the repo counted as personal and how that was decided, and any gaps: sources that did not exist, reasons not recorded, an ambiguous personal call still open. State that the files are uncommitted. When `docs/` is gitignored, say so in the report with the rule that ignores it, because the files exist on disk but git will not track them. End with one next action doable in under two minutes, usually reviewing `docs/decisions.md`.
