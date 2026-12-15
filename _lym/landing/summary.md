# Document the headroom lint's bound for a merge of a parent's parent

`internal/patternlint/doc.go` gains a `Bound:` sentence under `# Merges of the parent`.
It states that a branch merging its parent branch's own parent must cut the combined growth past its limit itself.

## Why

`latestParentMerge` counts a merge as the parent's only when the lint's base holds the merged commit.
A branch that forks from a parent branch and merges that parent's own parent has a base on the parent branch.
The base lacks the merged commit, so the merge raises no limit and the combined growth of `PATTERN.md` is a finding.
Worked by arithmetic, not run: the parent branch and its own parent each add 150 bytes from 200 under the line.
The lint then reports "cut 100 bytes" though neither side passed the line.

## Design decision

The change keeps the lint's behaviour and documents the bound.
The alternative was to pass the tip of the parent branch to `Lint` and `BaseAt`, and to count a merge whose merged commit is an ancestor of either the base or that tip.
That reaches four callers: `runLints` in `internal/gatecli/failurereport.go`, `lintPatternCmd` in `internal/loomcli/lintpattern.go`, `NewVerifyGate` in `internal/loomshed/verifygate.go` and `PatternBaseReader` in `internal/loomshed/patternplan.go`.
It also needs a reader that resolves the parent branch's own parent from inside the worktree, and none is settled.
The bound stays documented until that change is made.

## To check

- The diff is a comment in `internal/patternlint/doc.go` only; no code path changes.
  Nothing was built or run here.

## Merge danger

**Door:** two-way
**Blast radius:** patternlint
