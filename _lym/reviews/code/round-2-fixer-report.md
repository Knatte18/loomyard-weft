---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, code round 2

## Changes

- F1, commit `3cf0b6cf3`: `installHostWaitLimit` in `cmd/lym/main.go` returns early only for an empty strand, an internal command and a detached child.
  Every other strand process installs the `sync.OnceValue` limit.
  Inside it, a new helper `resolveLocation` resolves the worktree.
  On success the dirs come from `fabricengine.ConfigDirs`; on failure they are an empty `configengine.Dirs`, and the failure is logged at Debug.
  `shuttleengines.KeepWarm` then answers a bounded cap, its fallback `shuttleengine.DefaultAwaitCap` included.
  `cmd/lym` passed the gate.
  No test was added, since the review named no coverage gap.
- F2, commit `a0a7ee283`: `runCoreWithin` in `internal/gitexec/gitexec.go` loops so that no host wait runs under the in-flight marker.
  Each pass calls `awaitHost`, then `pauserecord.Network`.
  A held pass calls `done()` and goes round again; the pass with `held == 0` leaves the loop and defers its `done`.
  `awaitHost` in `internal/gitexec/hostgate.go` takes the time already waited and returns the new total.
  It gives `Gate.Wait` the installed limit minus that total, floored at zero, so the waits of one call stay within one cap.
  The `runCoreWithin` doc comment and the Host wait section of `internal/gitexec/doc.go` say the re-read runs before the call is marked again.
  `internal/gitexec` and `internal/fabricengine` passed the gate.
  No test was added, since the review named no coverage gap.
  The existing pause-hold test (`gitexec_unix_test.go`) still passes.
- F3, commit `c8b3c70bb`: the `push_ceiling_s` comment in `internal/fabricengine/template.yaml`, the `PushCeilingKey` doc and the `PushTiming.Ceiling` comment in `internal/fabricengine/config.go` name the driven run's network re-step wait as the key's second use.
- Self-check fix, commit `7744345b5`: the `SetHostWaitLimit` doc in `internal/gitexec/hostgate.go` no longer says the limit runs at most once per remote call.
  It says the limit runs only when a wait stands, and again for each later read of that wait by the same call.

No test was added or changed, so no red-check applies.
`lym loom lint-comments` passes against the merge base.

## Self-check

Lens reports are saved beside this report as `round-2-fixer-report.lens-<lens>.md`.
All four forks returned a report.

- fix-consistency, LOW: the `SetHostWaitLimit` doc said the limit runs at most once per remote call, and the F2 loop makes that stale. Fixed as proposed in `7744345b5`.
- fix-proposal, LOW: the same finding, merged with the one above. Fixed in `7744345b5`.
- fix-code-correctness: two LOW points it judged no findings, which I accept. One was a lazy cwd read in F1, with nothing in the code that changes the directory between install and the first wait. The other was a note on the F2 paths, with no defect.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
