---
name: perf-review
description: Profiling-first runtime performance audit. Find the 5 slowest spots, classify each against cache/data-structure/async/DOD patterns, and report before changing anything.
license: MIT
metadata:
  author: Atharv
  version: "1.0"
---

# Runtime Performance Review

Profiling-first performance audit. Find real bottlenecks before changing anything.

## Procedure

1. **Profile first.** Find the 5 slowest spots and how much time each takes. No guessing.

2. **Classify each spot against exactly one case:**

   - **Existing cache** — Caching is a symptom of a slow design. Don't add more caches. List every cache in the codebase; flag which ones are hiding a slow design. Redesign to be fast without the cache.

   - **Hot loop hitting hash tables** — Can those hash tables become flat arrays? Can pointers become indices into the array? Can the most-used data pack into the upper bits of the index?

   - **Many objects, few fields read per pass** — Should this be structure-of-arrays (SoA) instead of array-of-structures (AoS)?

   - **Independent awaits in sequence** — Run them in parallel.

   - **Nothing matches** — Rewrite using data-oriented design principles.

3. **For each spot, record:**
   - Current time (measured, not estimated)
   - Which case it matched
   - File and line numbers to change
   - Expected speedup

## Output format

Report first. No code changes until the report is approved.

```
Spot 1: <location> — <Xms / X% of runtime>
  Case: <which case>
  Change: <file>:<lines>
  Expected: <Nx faster / Xms saved>

Spot 2: ...
```

## Notes

- If profiling data is unavailable, say so and ask for it. Never estimate hotspots.
- "Expected speedup" is a rough order-of-magnitude — don't fabricate precise numbers.
- This covers runtime algorithmic performance. For web loading/Lighthouse, use the `performance` skill instead.
