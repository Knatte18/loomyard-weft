---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "Did not remove `internal/fabricengine#Open` from card 4's Uses. The card's test calls `Fabric.MergeContinue`, and a `*Fabric` comes from `fabricengine.Open` (internal/fabricengine/broadmerge_test.go:164). The three new entries are added beside it, and The facts no longer opens the pair."
  - id: F18
    disposition: fixed-differently
    reason: "Made the proposed change and added what it left open. Under the proposed rule `--soft` takes no `IsCommit` lookup, so a mode-less `--git-dir` row covers the lookup's `RepoAt`. `Alias` had the same missing-options gap, and `:/<text>` answers false under the `^{commit}` suffix."
---

## Changes

An earlier fixer session over this review left its changes in the plan.
This session checked each against the code, kept it, and added the last item below.

- **F16, card 4.** Edit lists `hostRunReason` in place of `moveOwnRef`.
  **The mark.** and **ImpactSummary:** are rewritten as proposed.
- **F17, card 4.** **Uses:** gains `LoadConfig`, `ConfigDirs` and `NewTopology` and keeps `Open`.
  The `OwnName`, `OwnTip` bullet reads the branch through `NewTopology`.
- **F18, card 7.** `IsCommit` takes a `RepoAt`.
  The `reset` bullet defines the path form and the commit form.
  `TestRead` gains the `--git-dir` reset rows and the trailing `--` rows.
- **F18, card 8.** `IsCommit` hands on `--git-dir` and `--work-tree`.
- **F18's unverified fact.** On git 2.53.0, `reset --hard HEAD~1 --` and `reset HEAD~1 --` move the branch
  (self-check fork, in a throwaway repository).
- **`Alias`, cards 7 and 8.** `Alias` takes a `RepoAt`, which also holds `-c` and `--config-env`, and `TestRead` gains a row.
- **`:/<text>`, card 8.** `IsCommit` and the reset's `Rev` resolve in two steps, and the tier1 test gains a `reset :/<subject>` row.
- **`Alias` option form, card 8.** New this session: the long options are handed on in their `=` form,
  since `subcommandAt` (internal/gitexec/transport.go:147) takes the word after a long option as the subcommand.

`lym loom validate-plan` passes after the last edit, with informational findings only.
No test code changed, so no red check applies.

## Self-check

No fork had a finding.

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
