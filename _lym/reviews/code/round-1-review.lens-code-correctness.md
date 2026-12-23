```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens, stepping through every function and branch the diff adds or changes. I ran no tests; all results come from tracing.

**List: function or branch, case run, result**

Production
- `readPairOtherPrefix` (`fabricengine/pairbranch.go`): with no origin remote it still returns nil early, and with one it goes on. Nothing read the removed assignment. Correct.
- `PairBranchFacts` comment: matches the field that is left. Correct.
- `ReplayVerdict`: a seed commit still lands in `Dropped` through `classes.Seed`. Correct.

`flowwalk_test.go`
- `walkFlow`
  - Phase request, all-done list, failed second action (ends its list), reread after a failure, no end in 40 steps (`Fatalf`): correct, and list and reread handling match `executor.go:145-164`.
  - A read that fails: phase is recorded, unlike the engine. See F2.
  - An answer holding a `Refusal`: returned as a normal end. See F2.
- `ranActions`, `checkFlow`, `checkVerdicts`, `read`: moved unchanged. Correct.
- `checkFlowEnds`
  - Row wanting the empty answer: rule and verdict are both compared. Correct.
  - Row wanting a refusal: the verdict column is not compared. See F4.

Rebuilt walks
- `walkAdd`: first read before the lock, second under it, origin record read, tracked fork, rollback cut. Correct. Clearing `Read` replaces the map on a copy, so callers' facts are untouched.
- `walkCleanup`: failed delete, handover, no actions. Outcomes are correct; the phase check is gone. See F1.
- `walkRemoteWarp`: failed seam call, second read, delete. `LandedRead` is set at the same point as before. The phase check is gone. See F1.
- `walkRemoval`: first read with no outcomes, reread after the commit, failed action. Correct. The phase is now recorded before the read, which `onRead` does not look at.
- `walkTeardown`: failed origin read. The existing traces are unaffected, because `TeardownChild` only tests for `PhaseUnderLock`. See F2 for the mismatch.
- `TestRecordsSideLanding`: failed push, two waits, backoff used up. Correct.

Changed tables
- `TestAddFlow` stops: empty text against wanted text, kept error value. Correct. `AdoptCheckedOut`: see F3.
- `TestAddPreflightRules`: nil and non-nil refusal. Correct.
- `TestCloneFlow`: stop before the hub, stop after it (teardown), plain error, `*Refusal`. Correct. The `append` calls use capped slices, so no backing array is shared.
- `TestCheckoutFlow`: failed switches, created branch, detached records, half-run inverse. Correct. Refusal rows: see F4.
- `TestCommitFlow`: invalid tag, failed head read, unborn warp, weft no-op. Correct.
- `TestReconcileSweepFlow`: vanished, recreated, failed wire, blank marker, failed removal. Correct; `resultOf` always has one pair.
- `TestPairBranchFlow`, `TestCodeTipSettle`, `TestWarpBindingVerdict`: each ended row traced. Correct.
- `TestJudgePairHealth`: `errors.Is(err, nil)` holds only for a nil error, so an unexpected error still fails. Correct.
- Junction, scratch, layout and weft-probe tables: empty and non-empty text, all reads set. Correct.
- Trailer, exclude, URL, worktree-list and time tables: line break in a tag, slash with `.git`, both time orders. Correct.

**Findings**

**F1. MEDIUM, design. `internal/fabriccore/cleanup_test.go:75` and `internal/fabriccore/remotewarp_test.go` (`walkRemoteWarp`)**
- **Summary:** the rebuilt walks no longer check that the cleanup and remote-sweep reads are asked for under the lock.
- **Before:** both drivers called `t.Fatalf` unless `answer.Phase` was `PhaseUnderLock` and the read was the expected field. The new `onRead` ignores its fields and never looks at the phase.
- **Case, remote sweep:** change `PhaseUnderLock` to `PhasePreLock` at `remotewarp.go:193` alone. The old driver failed; the new walk gives the same trace and passes.
- **Case, cleanup:** change both uses at `cleanup.go:295-296`. The orphan read and the branch delete then run with no lock requested, and the walk still passes.
- **Why it matters:** D7 keeps "lock before read" as an order that is itself a guard. Commit `9dd1a2bb8`, which removed the checks, carries no `Loosened-Check:` trailer.
- **Fix:** in each `onRead`, fail unless the newest entry of `snapshot.Phases` is `PhaseUnderLock` and the fields are the expected one.
- **Evidence:** diff piece 001 (`cleanup_test.go` hunk), diff piece 005 (`remotewarp_test.go` hunk), `cleanup.go:295-296`, `remotewarp.go:173-193`.

**F2. LOW, design. `internal/fabriccore/flowwalk_test.go:26` and its `default` branch**
- **Summary:** the shared driver differs from the engine on a failed read, and hides a refusal.
- **Failed read:** `walkFlow` records the phase before `onRead` runs, even when that read fails. The engine records a phase only after its read succeeds (`executor.go:122-128`), and the old `walkTeardown` recorded it only when a field was read. A rule that wrongly takes the phase as proof of the read would pass here.
- **Refusal:** an answer with a `Refusal` falls into `default` and comes back as a clean end. The old `walkAdd` failed on any final answer that was not empty.
- **Impact:** no row I traced gives a wrong result today, but later tests will build on this driver.
- **Fix:** call `t.Fatalf` on a non-nil `Refusal`, and record the phase only when `onRead` added no `ReadFailures`.

**F3. LOW, design. `internal/fabriccore/add_test.go:239-243`, row `AdoptCheckedOut`**
- **Summary:** the row's code-worktree entry has no effect, so half of `FindAdoptCheckedOut` is unchecked.
- **Case:** the code entry is prunable and the records entry holds the branch. Dropping `!entry.Prunable` from the code loop (`addpreflight.go:81`) still gives a non-nil `Held` and the same stop. Deleting the code loop does too.
- **Impact:** the removed `AdoptCheckedOut` table told these cases apart. Git itself refuses a second checkout of a branch, so the effect is limited.
- **Fix:** have the row also check that the holder is the records worktree at `/held`, and add a live code holder to the same stop.

**F4. NIT, consistency. `internal/fabriccore/checkout_test.go:68-76`, the refusal rows**
- **Summary:** their `verdict{}` column is never compared, and would be wrong if it were.
- **Case:** these snapshots have every read made and no `CodeBranchErr`, so `CheckoutVerdict` returns `Regenerate: true`. `checkFlowEnds` skips the verdict because the wanted answer is a refusal. The old `Refused` row did check that a refused checkout regenerates nothing.
- **Fix:** build the `RecordsDirty` snapshot with only the guards read, and check its verdict.

**Tool calls (2)**
1. Searched for uses of `Phases`, `ReadFailures` and `Reread`, and read the loop in `internal/fabricengine/executor.go`: the engine's run loop was not in the manifest, and `walkFlow` has to match it.
2. Read the base version of `add_test.go`'s stop and rollback tables, the current stop check, the `commit_test.go` helpers and the phase constants in the teardown, removal, cleanup and remote-sweep rules: the diff did not show these unchanged parts.

I created no throwaway repository.
