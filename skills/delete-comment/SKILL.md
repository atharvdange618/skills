---
name: delete-comment
description: Remove unnecessary code comments. Categorise every comment as Tautology, Excuse, Stale, Decision Record, or Constraint, delete or relocate it, offer a type, test, or lint in place of a constraint comment, and tighten the comment ratchet.
license: MIT
metadata:
  author: Atharv
  version: "1.1"
---

# Delete comments

Take a look at every code comment in the scope the user names (a file, a directory, or the repo). Categorise each comment:

- **Tautology**: simply repeats what is already visible from the code. Action: delete.
- **Excuse**: lets a hacky implementation pass, and the hack then propagates. Action: delete the comment and file an issue to fix the implementation underneath it.
- **Stale**: references code or implementation information that is no longer relevant. Action: delete.
- **Decision Record**: documents an important, non-obvious decision. Action: move it into an ADR under `docs/adr/` (next number, `NNNN-short-title.md`), keeping the reason and the rejected alternative, then delete the comment.
- **Constraint**: says `do not remove`, `do not change`, or `talk to X before changing`. Action: leave a keep only when it names something we cannot change. Otherwise offer the cheapest type, test, or lint that encodes the constraint. Wait for approval. If approved, add the check, then delete the comment. If declined, delete the comment and report the constraint as open.

Rules of the pass:

1. JSDoc comments are allowed and stay unless they are tautology or stale. A `/** ... */` block that restates the signature is a tautology.
2. Tool directives are not prose and stay: `oxlint-disable-next-line`, `ds-ok:`, `ts-expect-error` and similar markers a linter or checker reads. The ratchet counts them, so they sit in the baseline.
3. Work directory by directory. After each directory, if the project has a comment ratchet (for example `scripts/check-comments.mts` with a baseline JSON, as in AudienceSignal), run its write command only when the user approves tightening, then run the check, lint, typecheck and tests. If the project has no ratchet, skip that step and run lint, typecheck and tests.
4. Never use the write to reformat untouched lines. Deleting a comment deletes its line only.
5. Report per directory: comments deleted by category, ADRs written, issues filed for excuses, constraint encodings offered or added, and lines shed. AudienceSignal baseline at ratchet install (2026-12-10): 996 non-JSDoc comments in 206 files, about 950 lines, against 2,449 comment lines in total including JSDoc.

A comment ratchet bans net-new non-JSDoc comments per file in CI, so the baseline only moves down. AudienceSignal's is `scripts/check-comments.mts` with `scripts/comment-baseline.json` (`npm run lint:comments`). Deleting comments is always allowed.
