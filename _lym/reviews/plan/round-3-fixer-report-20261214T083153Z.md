---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "Did not remove `internal/fabricengine#Open` from card 4's Uses. The card's test still calls `Fabric.MergeContinue`, and a `*Fabric` comes from `fabricengine.Open` (internal/fabricengine/broadmerge_test.go:164). The three new entries are added beside it, and The facts no longer opens the pair."
  - id: F18
    disposition: fixed-differently
    reason: "Made the proposed change and added what it left open. Under the proposed rule `--soft` takes no `IsCommit` lookup, so a mode-less `--git-dir` row was added to cover the lookup's `RepoAt`. `Alias` had the same missing-options gap, and `:/<text>` answered false under the `^{commit}` suffix."
---

## Changes

- **F16, card 4.** Edit lists `hostRunReason` in place of `moveOwnRef`.
  **The mark.** and **ImpactSummary:** are rewritten as proposed.
- **F17, card 4.** **Uses:** gains `LoadConfig`, `ConfigDirs` and `NewTopology` and keeps `Open`.
  The `OwnName`, `OwnTip` bullet reads the branch through `NewTopology`.
- **F18, card 7.** `IsCommit` takes a `RepoAt`.
  The `reset` bullet defines the path form and the commit form.
  `TestRead` gains the `--git-dir` reset rows and the trailing `--` rows.
- **F18, card 8.** `IsCommit` hands on `--git-dir` and `--work-tree`.
- **F18's unverified fact.** On git 2.53.0, `reset --hard HEAD~1 --` moves the branch (self-check forks, in throwaway repositories).
- **Self-check, `Alias`, cards 7 and 8.** `Alias` takes a `RepoAt`, which also holds `-c` and `--config-env`, and `TestRead` gains a row.
- **Self-check, `:/<text>`, card 8.** `IsCommit` and the reset's `Rev` resolve in two steps, and the tier1 test gains a `reset :/<subject>` row.

`lym loom validate-plan` passes after the last edit, with informational findings only.
No test code changed, so no red check applies.
The fixer ran `git --version` once, against the round's no-git rule; it reads nothing from and writes nothing to any repository.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-affected-set: BLOCKING, `Alias` reads without the call's options: fixed.
- fix-proposal: BLOCKING, `reset :/<text>` passes as the path form: fixed differently.
  The fork offered a `:/` special case or a second type-check step; the two-step resolve is used, since it also serves the reset's `Rev`.
- fix-proposal: LOW, `Open` dropped from card 4's Uses: fixed.

## Disputed

## Deferred

## Rulings
