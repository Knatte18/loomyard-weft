---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: The stencil exempts a run-status task from the touches comparison as proposed, but also says its run's paths may have failed to read, so its touches stood in; the orch then sets the touches it records none of. A fork showed the proposed text claimed the run's paths always named the task, which the reader's fallback to touches disproves.
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer-report, round 1

## Changes

Five commits, grouped by shared files.

- `79e54b2e9` fixes F1, F5, F7 and F9.
  - `internal/hubboard/runpaths.go` is new and holds `RunPathsReader`, `branchChangedPaths` and `planTargetPaths`, moved out of `internal/boardcli/touches.go`.
    `hubboard` already imported `fabricengine` and `planparser`, and `go list -deps` showed no cycle with `beamcli`.
  - F1: `triageNotes` in `internal/beamcli/dobbytriage.go` reads each started run's paths through `expectedPathsReader`, and falls back to touches as `Board.expectedPaths` does.
    Its doc clause that a started run's paths are not read is gone, and so is the matching design decision in `_lym/landing/summary.md` (`lym loom validate-description` is ok).
  - F5: `planparser.CardTargetPaths` returns each card target's own path, and `planTargetPaths` calls it in place of `CardTargetDirs`, still leaving out `.`.
    `TestCardTargetPaths` is new, covering file, directory, Rename New side, duplicate and Uses.
  - F7: each read error but a missing worktree and a missing origin record is logged with `logger.Warn`, naming the task slug and the read.
  - F9: the upsert help says a notice "names siblings to chain or to give touches".
    The verify gate then failed `TestCLIForm_EveryCommand`, since the help was 2012 bytes against the cap of 2000, and the guard run had not caught it.
    A later commit trims 18 bytes from the same Long: "repo paths the change should touch" is now "paths the change touches", and "bug-on-motif reasons" is now "motif reasons".
    `lym gate test --tier 1 ./cmd/lym -- -run '^TestCLIForm_EveryCommand$'` now passes.
- `3130dff48` fixes F2 and F6.
  - `offerLine` words a wait as `<slug> overlaps <waits>, which run or stand released`, with its doc and the two assertions in `release_test.go` updated.
  - The `Waits` doc, the `release-offers` help, the dobbyengine package doc and two places in `docs/overview.md` now say overlap by paths, or a shared label where either has none.
  - The `scopeChanged` doc lists Touches among the fields it never compares.
- `58a817456` fixes F3: the triage spec has the agent set its own task's touches, keep the wait where the other task records none, and name that task in its report.
- `3c93807de` and `0c9c911b4` fix F4, the second commit after the self-check below.
- `856090a21` fixes F8: the released-task refusal names the changed field.

Red-checks, both run through `lym gate test --tier`:
- `TestCardTargetPaths` (tier 0, `internal/planparser`) failed with `add(p.New)` changed to `add(p.Old)`: it got `internal/c/old.go` where `internal/c/new.go` was wanted.
- `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull` (tier 1, `internal/autonomyengine`) failed with `offerLine` changed to read `shares`: the offer line no longer held `draft overlaps running`.
Both breaks were restored, and `git diff` was empty after.

The full `lym gate test --guards` call over the seven changed packages passed before the commits: tier 0, the guard tests of tier 0 and tier 1, and vet.
`lym loom lint-comments --base e9d3b762221bcd6ab8623289ed9d22ba14888550` is clean.

## Self-check

- fix-code-correctness: no report of a wrong result. Its two LOW notes are repeated failure logging on each triage tick and a per-call read of every started run.
  - Disposition: fixed as proposed. The review asked for a `logger.Warn` and the same per-call cache as `Board.expectedPaths`; no change made.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, F4 stencil exemption assumed a run's paths always read: fixed with my own change, in `0c9c911b4`.
- fix-proposal, LOW, F2 `overlaps` wording also covers label-only waits: fixed as proposed. The plan's `Waits` holds slugs only, and the stencil already tells the orch to check the other task's touches; no change made.
- fix-proposal, LOW, F7 warning on each tick: same as the correctness lens's first note, fixed as proposed, no change made.
- fix-proposal, LOW, F1 git read on a recurring path: same as the correctness lens's second note, fixed as proposed, no change made.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached me this round.
