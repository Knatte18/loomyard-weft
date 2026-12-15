# Headroom lint: a parent merge's growth is no branch's own

`lym loom lint-pattern` failed a branch whose `PATTERN.md` stayed under the headroom line before it merged its parent and passed it afterwards.
Two branches that each add a little stay under the line alone, and the merged overview exceeds it.
The growth came from the merge, not from the branch, and only the other party could cut it.
`lym gate test` hid the problem, since its `pattern` lint compared the working tree with HEAD while the landing lint compared it with the merge base.

Closes #469

## What changes

- `pattern.Headroom` takes a third argument, `mergedBytes`, and judges the overview against `pattern.HeadroomLimit`.
  The limit is the largest of the base size, `HeadroomBytes` and the size a merge of the parent left, and the merge raises it no higher than `MaxOverviewBytes`.
  A merged overview still answers to the hard cap.
- `patternlint.Lint` measures from a `patternlint.Base`, which `patternlint.BaseAt` reads.
  `BaseAt` replaces `OverviewAt`.
  It carries the overview at the base commit and the size the branch's latest merge of its parent left the overview at.
  `Lint` always compares the working tree with the base, or with HEAD when no base is given; `--base` no longer compares HEAD with the base.
- `lym gate test` runs a key's `pattern` lint from the same base its `comments` lint uses:
  the merge base with the parent tip the run's merge record names, else with the pair's parent branch.
  Outside a hub, or with no parent, both lint from HEAD.
  Only `tiers` still lints against HEAD.
  A failed `pattern` lint names `lym loom lint-pattern --base <base>` as the way to check a fix, as `comments` already did.
  The failure-report code for the two lints is now shared (`branchBaseLints`, `branchLintBase`).
- The plan checks `pattern-headroom` and `pattern-card-headroom` read the same `Base`, so a plan check and the lint agree.
  `pattern-card-headroom` measures each card from the merge base, not from the overview the cards before it leave, and never flags a card that does not grow the overview.
- The gate-fixer stencil tells the fixer to pass `--base` to `lint-pattern` as well as `lint-comments`.
- `docs/overview.md`, `contracts/specs/loom-plan-checks-spec.md`, `pattern/PATTERN-gate-slot.md`, the `lint-pattern` help text and the gate template's lint comment state the new base and the merge rule.

## Design decisions

- A merge counts as a merge of the parent only when the merge base commit holds the commit it merged.
  A merge of any other branch leaves its growth with the branch.
- Only the latest merge of the parent raises the limit, and only by what the branch did not own.
  The bytes the branch was already over its limit before the merge are taken off, as far as the merge still holds them, so a merge never clears growth the branch had to cut anyway.
  A second merge of the parent is read the same way against the first.
- Growth after the last merge is the branch's own and is a finding.
- The lint takes the merge's own size as given, so text a merge's resolution adds is read as the merge's, not the branch's.
  `internal/patternlint/doc.go` records this as a bound.
- The fix lowers no cap and adds no way to skip the lint: the hard cap of `MaxOverviewBytes` still binds every tree.

## To check

- A merge whose merged commit the base does not hold is still measured against the headroom line.
  `latestParentMerge` accepts a merge only when `IsAncestor(merge.parentTip, base)` holds, so the branch must cut the combined growth of any other merge itself.
  This change leaves that case as it was.
- `mergedBytes` in `internal/patternlint/lint.go` calls itself for the merge before the latest one, once per earlier merge of the parent.
  A branch with many parent merges costs a few git calls per merge on each lint; no benchmark was taken.
- The new tests were not run: `internal/pattern/headroom_test.go`, `internal/loomcli/lintfamily_integration_test.go`,
  `internal/loomshed/gates_test.go` and `internal/gatecli/scopes_integration_test.go`.
  Run them through `lym gate test` over those packages before landing.

## Merge danger

**Door:** two-way
**Blast radius:** headroom
