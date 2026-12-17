```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes in `internal/runpusher`.

**Function or branch, case run, verdict**

- `refusal.await`: same reason given twice → stored once. Correct.
- `refusal.hold`: `landing=true` → goes to `awaited` only. `landing=false` → reason and way forward added in step. Correct.
- `refusal.merge`: other has 2 reasons and 1 awaited → both lists kept in order and parallel. Empty other → no-op. Correct.
- `unrecordedBlockers`, `RunLanding` returns an error → the error propagates. As with a `RunPastFinalize` error, the pusher stops on a non-owed error. Consistent and correct.
- `unrecordedBlockers`, run reads running when `RunPastFinalize` is read, then finishes before `RunLanding` reads → the blocker is not landing and a refusal is recorded. **Wrong** (F1).
- `RunLanding` (live seam):
  - Pair gone → false. Unreachable anyway, because `RunPastFinalize` already returns true for a gone pair. Correct.
  - Status missing → false. Correct.
  - Status paused, blocked or failed → false, so the push is refused, as the answer key wants. Correct.
  - Running with driver lock held → true. Correct.
  - Running with the driver lock free and the run lock held → true. Correct.
  - Running with both locks free (dead driver) → false. Correct.
  - Status read as running, then both locks released before the probe → false. **Wrong** (F1).
- `lockHeld`:
  - Directory absent → free. Correct.
  - Directory present and lock held by another process → true.
  - Lock free → takes the lock, then releases it; a release error is returned. Correct. Side effect: see F2.
- `pushParent`, awaited loop after `decideParentPush`:
  - No candidate (no landings, blockers only) → `holdWholeParentPush` stops and awaits through `hold`. Correct.
  - Awaited commit newer than every candidate → awaited and pushed is false. Correct.
  - Older unblocked tip `tip-one` with a newer awaited commit `tip-two` → `tip-one` is pushed and the cause stays awaited. Correct.
- `pushParent`, `ParentOwner` or `RunOwner` error → returns owed with nothing awaited; the pass is retried anyway. Correct.
- `pushParent`, parent owned by another machine → refusal recorded and the awaited cause dropped. Correct, since the push is refused regardless.
- `decideParentPush` and `holdWholeParentPush` → `hold` per blocker. The `wholeHeld` elsewhere check is unchanged, and an awaited blocker never sets `elsewhere`. Correct.
- `settleParent`:
  - Awaited only, `unsettled` nil → `errors.Join(nil, x)` is `x`, wrapped in `owed` → `errParentOwed`, no `RecordRefusal`. Correct.
  - Awaited plus `unsettled` → both joined into one owed error. Correct.
  - Awaited plus a real reason → the refusal is recorded and the awaited text is not in it. Correct.
  - After a push, the second `settleLandings` replaces `held`; `merge(pushHeld)` keeps the awaited causes. Correct.
- `settleParent` over time: the owed error is written to `LastFailure`, and `recordAttempt` doubles the retry interval up to the ceiling. The push-now mark from `RecordLanding` wakes the pusher early. Correct.
- Test fake `Carries`: `slices.Index` returns -1 for a commit not in `history`, so any unknown commit reads as carried. No row hits this. Not a finding.

**Findings**

- **F1 (MEDIUM, design)**: `internal/runpusher/parent.go:526-542` and `internal/runpusher/parentseams.go:267-283`.
  - The ledger entry, `RunPastFinalize` and `RunLanding` are read at separate moments.
  - A pass can see: entry with no landing → `RunPastFinalize` reads running → the run records its landing and ends, writing status done and releasing its locks → `RunLanding` reads done or free locks → false. The same can happen inside `RunLanding` itself, between its status read and its lock probe.
  - That pass then records the refusal over a landing already recorded. This is the false notice the answer key forbids ("A notice goes out only once the run has halted or its driver is dead"), in a narrower window.
  - Fix: read `RunLanding` before `RunPastFinalize`, or re-read `RunPastFinalize` when `RunLanding` answers false. Either way a run that finished in between reads as past and is skipped.
  - Evidence: `parent.go:526-542`, `parentseams.go:259-283`; status turns done only after `recordLanding` (`landingshed/finalize.go:976-991`).
- **F2 (LOW, design)**: `internal/runpusher/parentseams.go:276-279`, with `lockHeld` at `parentseams.go:91-100`.
  - When the driver lock is free, the probe takes the run lock briefly with `TryAcquireWriteLock`.
  - The run lock's acquirers take it with no grace: `Shed.Run` and `Shed.Step` at `shedengine/run.go:542,600`, goto at `goto.go:93,256`, and resume's probe at `loomcli/resume.go:244-246`.
  - So a hand-stepped step, or a driver or resume starting at that instant, gets `ErrShedBusy` ("shed is already running") or a resume refusal. This is transient: `loomcli/halt.go:112` makes a busy refusal no halt.
  - Other probers (`battencli/wire.go:178`, `pairteardown` `runLockFree`, `dobbynotice.go:375`) share the pattern. The driver lock's acquirer waits `lock.ProbeGrace`, so the driver-lock probe is harmless.

Throwaway repositories created: none.

Tool calls:
1. grep for `ErrShedBusy` handlers and read `loomcli/resume.go:236-252`: needed to judge what the run-lock probe's collision does to steppers and resume; the manifest did not show how busy refusals are handled.
