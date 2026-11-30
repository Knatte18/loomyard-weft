---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds. The proposed time comparison was not made: a Stuck of the row recorded after the over-cap mark but before the over-cap Stuck is first returned (the aligned tip fails, then the resume's re-capture is refused) would read as the over-cap Stuck persisted. The row compares a count of its recorded Stucks instead, stamped just before the over-cap Stuck is returned."
---

# Round 2 fixer report

## Changes

**F1** — the over-cap Stuck survives a crash before the status write (`de9176cde`).

- `realign_over_cap` now stays in the plan-ahead record.
- A new key, `realign_over_cap_stuck`, holds the number of Stucks the row's history will hold once the over-cap one is recorded.
  `showOverCap` commits it and then returns the Stuck.
- `realign` returns the Stuck again while the key is zero or the history holds fewer Stucks than it names, and routes otherwise.
- The new seam `DependencyAwaitDeps.StuckCount` is wired in `dependencyAwaitDeps` over the run's status file, under the run id the shed's own status path uses.
  It counts a folded entry as `1 + Repeats`.
- The old clear commit and its restore on failure are gone.
- `envkit.FullEnv` and battencli's `intentionallyNil` carry the new seam.

What the finding left unverified, read in `internal/shedengine/run.go`:

- `appendOrFold` folds a budget-exempt Stuck into an identical preceding one, keeping `At` and setting `LastAt`.
  A comparison on `At` would therefore have missed a folded over-cap Stuck.
- The history entry holds no reason text, so an entry cannot be identified by its content.
- `loomcli` reads the status under `c.runID`.

Differences from the proposed change besides the comparison:

- No separate `p.mark` clears the reason before routing, since the count only grows and the reason is read from an unsettled record alone.
- The proposed `TestDependencyAwait_Call_ReAligns` row was not added: the "the re-align cap" row of the Stucks table already resumes after a recorded over-cap Stuck and asserts the reroute.

Tests:

- New Stucks row "the re-align cap after a crash lost its first Stuck".
- New `TestDependencyAwaitDeps_StuckCount` (`internal/loomcli/aheadwiring_test.go`).
- The two existing over-cap failure rows now assert the reason is kept with the stamp, where they asserted it cleared; one is renamed to match.
- The fixture's `call` records each Stuck it returns, as the history does.

Red-check, tier 0, with the history comparison dropped from `realign` and the count ignoring `Repeats`:

- "the re-align cap after a crash lost its first Stuck" failed: `Call() = done`, want a Stuck.
- "the re-align cap after the commit before its Stuck failed once" failed the same way.
- `TestDependencyAwaitDeps_StuckCount` failed: `StuckCount() = 2`, want 4.

Both pieces of code were restored before the commit.

Gate: `internal/loomshed`, `internal/loomcli`, `internal/battencli`, `internal/testkit/envkit` and `internal/shedrecipe` pass on the final tree.
At tier 1, `TestAheadAwait_OverRealHub` and `TestRecapture_OverRealHub` ran and passed on the tree of `de9176cde`.

Self-check fixes, comments only, one commit each: the wiring comment in `wiring.go`, the file header of `aheadwiring.go`, and the `overCapShown` comment.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW, `wiring.go` comment omits the status read: fixed as proposed.
- fix-consistency, LOW, `aheadwiring.go` header omits the status read: fixed as proposed.
- fix-affected-set, LOW, `overCapShown` comment says every row lost a Stuck: fixed as proposed.
- fix-affected-set, LOW, `wiring.go` comment (duplicate of the fix-consistency one): fixed as proposed.

## Disputed

## Deferred

## Rulings
