---
name: pr-audit
description: "Review a GitHub pull request end to end: a spec-plus-standards pass, an over-engineering (ponytail) pass, and a conventions-doc audit, deduped and posted as one GitHub review with inline comments. Use when asked to review a PR or a branch before merge, when given a GitHub PR number or URL, or after opening a PR with gh pr create."
license: MIT
metadata:
  author: Atharv
  version: "1.0"
---

# PR review

Three passes over one PR diff, run as parallel subagents so their contexts stay clean, then deduped and posted as a single GitHub review: a summary comment plus inline comments anchored to lines.

The three passes:

- **spec + standards**: does the code do what the PR description says, and does it follow the repo's own documented standards.
- **ponytail**: over-engineering only. Reinvented stdlib, needless deps, speculative abstraction, dead flexibility.
- **conventions**: the diff checked line by line against the repo's own standards docs (see step 0).

## 0. Find the repo's standards docs

Every repo keeps them somewhere different. Collect, in this order, whatever exists:

- `AGENTS.md`, root `CLAUDE.md`, `CONTRIBUTING.md`, and nested `CLAUDE.md` files in directories the diff touches.
- Rule-stating docs under `docs/`: folders or files named like `conventions`, `architecture`, `standards`, `adr`, `decisions`, `guidelines`.
- Lint and format config only as context for what tooling already enforces (don't re-report those).
- The user's global `~/.claude/CLAUDE.md`, which applies to every repo.

If the repo has no standards docs, say so in the summary and let the conventions pass infer conventions from existing code on the base branch instead.

## 1. Pin the diff

Pick the base remote: `upstream` if `git remote` lists it (fork workflow), otherwise `origin`. Call it `<remote>`.

```bash
gh pr view <n> --repo <owner>/<repo> --json title,body,headRefName,baseRefName,headRefOid,files,commits,mergeable
git fetch <remote> pull/<n>/head:pr-<n>
git fetch <remote> <baseRefName>
```

The review diff is `git diff <remote>/<baseRefName>...pr-<n>` (three dots, against the merge-base). The commit list is `git log <remote>/<baseRefName>..pr-<n> --oneline`. Confirm the diff is non-empty before spawning anything.

Tell each pass to skip line-by-line review of generated files, lockfiles, and committed data (fixtures, fetched datasets, eval output). They only flag problems like secrets or PII in them.

The **spec** is the PR description. Follow-ups it explicitly defers are not scope creep. If the description is empty, say so and let the spec pass report against the commit messages alone.

## 2. Run the three passes in parallel

Spawn three `general-purpose` subagents in one message. Each gets the diff command, the commit list, its brief below, and a 400-word cap. Each returns findings one per line as `file:line, one sentence`.

**spec + standards brief:** Report (a) requirements in the description that are missing or partial; (b) behaviour not asked for, where deferred follow-ups do not count; (c) requirements that look implemented but wrong, with a concrete failing input; (d) every place the diff breaks a rule in a repo standards doc, citing the doc and the rule; (e) Fowler smells from `references/smells.md`, which are judgement calls and lose to a repo doc. Fold in the **security**, **tests**, **error handling**, and **breaking-changes** lenses below.

**ponytail brief:** Over-engineering only. One line per finding: location, what to cut, what replaces it (name the stdlib call, native feature, existing repo util, or one-liner). End with `net: -<N> lines possible`. Correctness and security are out of scope for this pass.

**conventions brief:** Read every standards doc found in step 0 in full first. Then check the diff against each rule. Report each break as `file:line, [doc] rule, what is wrong`. A documented repo rule beats generic advice; where the codebase's real practice contradicts a stale doc, say so and side with the code. Fold in the **DB and performance** and **accessibility** lenses.

## 3. Dedupe and rank

Collapse findings that more than one pass caught into one, keeping the sharpest wording. Rank within each pass, most severe first. Keep the pass tag on every finding so the reader sees which lens raised it.

Split the set: anything with a clean `file:line` anchor becomes an inline comment; cross-file patterns, judgement notes, and deploy concerns go in the summary only.

## 4. Post one review

One `POST repos/<owner>/<repo>/pulls/<n>/reviews` call with `event: COMMENT` (never `APPROVE` or `REQUEST_CHANGES` unless the user says so), the summary as `body`, and the inline findings as `comments[]`.

- `commit_id` is the PR head SHA. Each comment needs `path`, `line` (a line present in the diff, added or context), `side: "RIGHT"`, `body`.
- Build the payload as a file and pass `--input`. A bad line number rejects the whole review, so verify anchors against the post-image file with `git show pr-<n>:<path> | grep -n`.
- In Git Bash, drop the leading slash on `gh api` paths (`repos/...`, not `/repos/...`) or the shell rewrites it to a filesystem path.
- Tag each inline comment with its pass: `[spec]`, `[standards]`, `[ponytail]`, `[conventions]`, `[security]`, `[tests]`, `[perf]`, `[a11y]`.

The summary body: what works in one paragraph, then findings grouped `Worth fixing before merge` / `Standards and conventions` / `Over-engineering` / `Notes, not blockers`. Plain sentences, active voice, no em dashes. No "Generated with Claude Code" footer, no Co-Authored-By, no AI attribution of any kind.

After posting, give the user the review URL and a three-line readout.

## Lenses

Fold these into the pass named in step 2. They are the checks the repo docs do not spell out.

**security:** secrets or keys in the diff; input validation at every trust boundary (route bodies, webhook payloads, IDs from the client); authz on every new endpoint and mutation; SQL built by hand instead of through the query builder; PII, money, or tokens landing in logs or in event payloads that get persisted; provider-supplied money or status trusted without re-verification.

**tests:** new branching logic, a parser, a money or auth path, or a bug fix with no test. Check the repo's testing doc for what it requires and whether the new code meets that bar. A fix with no regression test is a finding.

**error handling:** failures signalled by thrown typed errors, not silent returns or bare booleans; user-facing paths surface something, never render nothing; retryable and terminal states are distinguished; a side effect that runs after a commit cannot fail the whole operation.

**breaking changes:** a changed event payload, API response shape, DB column, or enum value that an in-flight request, a queued job, or an unmigrated row could still hit. Call it out as a deploy-ordering concern even when the code is correct.

**DB and performance:** a query per row where one join would do; where the repo uses soft deletes, a read of a soft-deletable table with no deleted filter, which for a left join belongs in the ON clause; a missing index on a new filter or foreign key; a transaction that wraps a network call; a list endpoint with no pagination.

**accessibility:** for UI diffs, keyboard reach and focus order, labels on controls, alt text, color as the only signal, live-region announcements for async state. Not optional on frontend changes.

## References

- `references/smells.md`: the Fowler code-smell baseline for the spec + standards pass.
