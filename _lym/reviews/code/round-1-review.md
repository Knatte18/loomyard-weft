---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    location: "internal/loomcli/finalize_queue_bisect_test.go:86"
    summary: "The Loosened-Check trailer of 717dad672 gives a worded reason, not a measured cause, for dropping the assertion that the culprit leader reaches its fixer"
    fix: "Leave the removal in place and defer this finding to the run's parent. The record's added entry asks for the removal and accepts its cost, and no figure reachable from the branch gives a measured cause: the trailer's reason is that the count read was the deleted fake's own field. What the target needs is a ruling that accepts the worded reason in place of a measured cause."
    origin: handler
  - id: F2
    severity: LOW
    class: consistency
    location: "internal/loomcli/finalize_queue_bisect_test.go:93"
    summary: "The expected chain base is now read from the chain commit under test (first^1) instead of the parent's own head, and the Loosened-Check trailer does not name that change"
    fix: "In internal/loomcli/finalize_queue_bisect_test.go, in the phase ACulpritLeaderLandsNothingAndStopsOverTheChainBase, replace `base := q.rev(first + \"^1\")` with `base := q.primeHead()`. primeHead is a method of parentFixture in the same package, which queueHub embeds, and the old assertion took its value from it. The culprit path moves the parent no further after its sync (bisectBatch with no passing prefix calls failAsCulprit, which merges into the task worktree only), so the head read after requireLandingStop is still the chain's base. Keep `first`, which the failure log assertion uses. Unverified: that the phase passes with this edit, and that it still fails once production merges another tip; run `lym gate test --tier 1 ./internal/loomcli -- -run TestFinalizeQueue_RunsLandOverOneHub` for the first."
    origin: lens:code-affected-set
---

The diff makes the change the amended entry asks for.
`spentFixerSeats` is gone from both files, no reference to it is left, and the culprit phase ends before a fixer could start.
I ran `TestFinalizeQueue_RunsLandOverOneHub` at tier1 on this tree: all six phases pass.

### [MEDIUM] The dropped fixer assertion has no measured cause

**Location:** `internal/loomcli/finalize_queue_bisect_test.go:86`, and the trailer of `717dad672`

**Issue:** The base asserted `seats.runs != 0`, that the culprit leader reached its fixer.
The diff removes that, and the trailer names the removal, but its reason is worded and holds no measurement.
The reason is true of the code: `runs` was a field of the deleted fake.
The record's added entry also accepts the loss: "The cost is that this phase no longer shows a culprit leader going on to its fixer."
The rubric files a removal the answer key asks for, with no reachable figure as its cause, as a `decision` for the parent.

### [LOW] The expected chain base comes from the commit under test

**Location:** `internal/loomcli/finalize_queue_bisect_test.go:93`

**Issue:** At the base, `base` was `q.primeHead()`, the parent's real head, read when the fixer started.
It is now the first parent of the chain commit that production built.
`leadBatch` hands one `base` value to `BuildChain` and, through `bisectBatch`, to `failAsCulprit`
(`internal/landingshed/finalize_batch.go:427`, `435`, `484`, `563`, `581`).
The merge record is therefore compared with a value from the same source, and nothing ties either to the parent's head.
One wrong base is still caught: the parent tip from before the sync is already merged into the task,
so `MergeCommit` would be empty and the same assertion would fail.
What is lost is the independent expected value, and the trailer names only the fixer assertion.

## Focus answers

- **`FinalizeFixAttempts = 0`:** it allows no fixer turn.
  `failAsCulprit` ends through `endSpent` when `rec.Spent >= 0`, and `gateAndFix` does the same for a run landing alone.
  A real config cannot hold 0, since `LoadConfig` refuses a value below 1.
  The test sets the struct directly and takes the same branch a run with spent turns takes, so this is not a defect.
- **`FixerSeats`:** it is nil, since `landingDeps` leaves it unset.
  No phase reaches a use of it.
- **Other phases on `deps`:** their gates pass, or blame another run, so they take the same path as before.
- **The three claims:** all are still asserted.
  `lines[1]` is the run over the first chain commit, since a two-commit chain is gated whole and then at length one.
  A different number of runs is fatal.
  A failure record naming the whole chain's log fails, because that log holds only the tip's commit.
  The base claim holds too, with the weakness in F2.
- **Trailer and message:** the fixer assertion is named, and the change of the `base` value is not (F2).
  The old check that only batch runs came before the fixer is now stricter: exactly two runs, both detached.
- **Comments and phase name:** they describe what the code now does.
  No stale reference to the fake or to a fixer step is left in `internal/loomcli`.

## Rejected

- `deps.Config.FinalizeFixAttempts = 0` repeats the zero value `parentFixture.finalize` already leaves: it states the setting the doc comment describes, and it holds if the fixture's config changes.
- No test covers a culprit leader going on to its fixer: the record's added entry accepts that gap by name.
- No `Root-Cause:` trailer: the added entry settles that the change fixes no bug.
