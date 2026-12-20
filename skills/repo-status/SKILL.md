---
name: repo-status
description: Read-only status report for the current repo. Pulls recent and open PRs, open GitHub issues, roadmap and TODO files, and next steps written in memory or context files (AGENTS.md, CLAUDE.md, handoff notes, and a memory folder if one exists), then ranks the most important next steps. Triggers on /repo-status, and when the user asks "where is this repo at", "status report", "what should I work on next here", or "catch me up on this project".
model: haiku
context: fork
allowed-tools: Bash(git:*), Bash(gh:*), Read, Glob, Grep
license: MIT
metadata:
  author: Atharv
  version: "1.0"
---

# Repo Status

Read-only. Never edit files, commit, push, comment on GitHub, or close anything. Gather, then judge.

## 1. Gather (run independent calls in parallel)

Skip any source that does not exist and say so in one line. Keep raw output out of the report.

- **Repo basics**: `git rev-parse --show-toplevel`, current branch, `git status -sb`, `git log --oneline -15`, unpushed commits (`git log @{u}..` if an upstream exists).
- **PRs** (needs `gh` and a GitHub remote; if `gh auth status` fails, note it and move on):
  - Open: `gh pr list --state open --limit 10 --json number,title,author,isDraft,reviewDecision,updatedAt,headRefName`
  - Recently merged: `gh pr list --state merged --limit 5 --json number,title,mergedAt,body`. Read bodies only far enough to learn what shipped and any follow-up or TODO lines.
  - For open PRs only: `gh pr checks <n>` to spot failing CI.
- **Issues**: `gh issue list --state open --limit 20 --json number,title,labels,assignees,updatedAt,milestone`. Note bug, priority and blocker labels, and milestones.
- **Roadmaps and plans**: Glob for `ROADMAP*`, `TODO*`, `PLAN*`, the top section of `CHANGELOG*`, and `docs/**/*{roadmap,plan,spec,todo}*`. Grep the source for `TODO|FIXME|HACK`; report only the count plus the 3 that look most serious.
- **Memory and context files**: `AGENTS.md`, `CLAUDE.md`, `.claude/**/*.md`, `HANDOFF*`, `NOTES*`, any `memory/` folder in the repo. If `~/.claude/memory/*.md` exists, also grep it for the repo folder name and the package name; those lines often hold dated next steps and decisions already made. If that folder doesn't exist, skip it without mentioning it. Look for lines with "next", "todo", "blocked", "follow-up", "deferred", "later".

## 2. Judge

Rank next steps in this order, highest first:

1. Broken or blocking: failing CI on an open PR, issues labeled bug or blocker, a red default branch.
2. Work in flight: open PRs waiting on review or a small fix, uncommitted or unpushed work.
3. Next steps written down by the user or a past session (memory, handoff, roadmap "now" sections). If `~/.claude/memory/decisions.md` exists, respect its dated decisions; never suggest reopening one.
4. Open issues and roadmap items, oldest and most referenced first.
5. TODO/FIXME debt, only if nothing above fills the list.

When sources disagree (a roadmap says X is next, a later memory note says X was dropped), trust the newer one and flag the conflict.

## 3. Report

Short plain sentences, no em dashes, no filler. Cite the source of each claim (PR number, issue number, file path). If a section is empty, write one line saying so.

```
# <repo name> status, <YYYY-MM-DD>
Branch: <branch> | Uncommitted: <n files> | Unpushed: <n commits>

## Where it stands
2-4 sentences: what shipped recently, what is in flight, overall health.

## Open PRs
- #12 Title (draft / needs review / checks failing), updated <date>

## Open issues
- #34 Title [labels], or "N open, none urgent" when the list is long and calm

## Roadmap and written next steps
- <item> (source: file or memory line, with date if any)

## What to do next
1. <action>: why it beats the others, time estimate in minutes or hours
(at most 5)

Conflicts or gaps: <stale roadmap, gh not authed, no remote. Omit if none.>

Next action: <the single first step, doable in under 2 minutes>
```
