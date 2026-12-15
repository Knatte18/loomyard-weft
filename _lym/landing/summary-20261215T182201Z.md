# State the headroom lint's bound on merging the parent's own parent

The headroom lint lets the size a merge of the parent left `PATTERN.md` at pass, up to the hard cap.
It counts a merge as the parent's only when the lint's base holds the merged commit.

A task that forks from a long-lived branch and merges that branch's own parent does not meet that condition.
Its base lies on the long-lived branch, which lacks the merged commit, so the merge raises no limit.
The task must then cut the combined growth past its limit, even when neither side passed the headroom line alone.

`internal/patternlint/doc.go` now says so, as a `Bound:` under `# Merges of the parent`.
The lint behaves as before.

## Design decisions

- **The bound is documented, not lifted.**
  The alternative was to tell `Lint` and `BaseAt` the tip of the parent's own parent too,
  and to count a merge whose merged commit either the base or that tip holds.
- **That alternative clears only the first such merge.**
  The task lands by a merge commit that is never fast-forwarded.
  The long-lived branch's first-parent line then holds a merge of the task branch, not of its parent,
  and `latestParentMerge` reads that line alone.
  A later task of the same kind would be charged for the first merge's combined growth.
- **It also costs more than the case is worth.**
  Every caller of the lint would carry a second base: `runLints`, `lintPatternCmd`, `NewVerifyGate` and `PatternBaseReader`.
  The documented way out is to cut the bytes the finding names.

## To check

- The later-merge case above is read from `latestParentMerge`, `mergedBytes` and the landing's merge options; no test reproduces it.

## Merge danger

**Door:** two-way
**Blast radius:** docs
