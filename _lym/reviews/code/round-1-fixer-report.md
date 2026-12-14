---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposal exempted every split word in list mode, which lets git tag --format $ZZ -l v9 create a tag, so a split word ahead of the list option now counts too; the proposed row git tag --format $(cat f) already counted before the fix, so $(pwd) replaces it."
  - id: F2
    disposition: fixed
---

## Changes

- F1, `internal/burlerengine/cluster.go`: `gitTagListsOnly` takes `invocation.splitting`.
  A word the shell may split keeps a `git tag` mutating outside list mode, and also when it stands ahead of the list-mode option.
  `isGitTagListOption` names the list-mode test, which now has two callers.
  Commits `cae52afba` and `8cc4e904b`.
- F1, `internal/burlerengine/cluster_test.go`: rows added to `TestFirstMutatingGitCommand`.
- F2, `internal/burlerengine/doc.go`: the package doc names the tag-writing option, short-option cluster and split-word exceptions.
  Commits `3fb170e33` and `8cc4e904b`.
- `_lym/landing/summary.md`: states the split-word exception; `lym loom validate-description` passes.

Red-checks, each run at tier 0 through `TestFirstMutatingGitCommand`:

- `git tag --sort=$X` after `X="a v9"`, `git tag --format $(pwd)` and `git tag --sort=$X --`: failed against the unfixed code with `found = false; want true`.
- `git tag --format $ZZ -l v9`: failed against the first F1 fix with `found = false; want true`.
- `git tag -l $X` (a `false` row): failed with `found = true; want false` when the final return was broken to `!hasOperand`.

The final state passes `lym gate test --guards ./internal/burlerengine`.

`git branch --sort=$X` has the gap the review notes for `gitBranchReadsOnly`;
it predates the reviewed change and is left as it is.

## Self-check

- fix-code-correctness: no findings.
  Its two side notes are covered: the `git tag -l $X` row is red-checked, and `git tag $X -l` now counts as mutating.
- fix-code-consistency, LOW (the change description lacks the split-word rule): fixed.
- fix-proposal, LOW (`git tag --format $ZZ -l v9` passes the audit and creates a tag): fixed.

The change made for the fix-proposal finding had no fork pass of its own.

## Disputed

## Deferred

## Rulings
