---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The code change is as proposed. The new test row wants 0 reconciles, not the proposed 1: ownerPreflight takes no reconcile for a Worktree-Teardown run whose task worktree is absent (internal/battencli/owner.go:259-266)."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The sentence states when a run's place frees instead of saying the count is unchanged, since an overview describes present behaviour and \"unchanged\" is edit history."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- **F1** (`c99e29fc2`): `reopenWindow` runs the client check before it reads `batten.close_window`, and its doc comment gives that order.
  `TestBattenPreRun_ReopensTheWindowWithNoClientAttached` gained the row `TeardownWithTaskWorktreeGone`.
  Red check: with the old order restored, the row failed with `battenPreRun() = battencli: reopen the window: read batten.close_window: task worktree gone`.
  The unverified fact in the `fix` key is false: the reconcile does not run on that path.
- **F2** (`1143e4b59`): the `batten run` help says why no `Close-IDE` row exists.
  Its closing sentence is shortened to stay within the help page cap.
- **F3, F4** (`59cab44f2`): `docs/overview.md` names the closed-window exception to the reopen and when a run's place frees.
  `slotsTaken` in `internal/dobbyengine/starts.go` skips a run whose entry ended.
- **F5** (`745dad299`): the probe warning says the key bindings and verbs that need the subcommand do not work.
- **F6** (`0c96923ad`): the `battenPreRun` doc names the closed window.
- **Outside the findings** (`eda2d7b28`): the gate failed `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, since `internal/testkit/envkit/envkit.go` held 1007 lines at the branch tip before this round.
  `driftDeps` moved unchanged to `internal/testkit/envkit/drift.go`.

Gate: `lym gate test --tier 0 ./internal/battencli ./internal/reedengine ./cmd/lym ./internal/testkit/envkit` passed after the split.
The one later edit rewrapped two comment lines in `internal/battencli/window.go`, and `lym loom lint-comments` passed on it.

## Self-check

No fork returned a finding.

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
