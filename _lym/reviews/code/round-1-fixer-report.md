---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed failed-pass row left the run unmoved, so it would still pass with the exit-code-0 guard removed; the row moves the run instead. The proposed refused row owed a full pass from the start, so its full-second-spawn assertion held without the refusal; the row starts under a re-exec so the first spawn is a continue pass."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "A parked-run case that only wants a pass on a moved run passes with the resume snapshot removed, since a zero snapshot always reads as moved; a stayed-where-it-stood case was added beside it. A first-pass case, named in the finding's summary but not in its fix, was added too."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Round 1 fixer report

## Changes

- F1, F5, F8: `TestRun_PassExitWakesTheLoop` in `internal/dobbyengine/loop_test.go` now takes a per-row pass function.
  It asserts the continue flag of every spawn, the one-second floor before each woken tick, and the run's failing-pass count and text.
  New rows cover history growth alone, a refused continue pass, a failed pass that moved the run, and a closed exit channel.
- F3: `collectExits` adds to `d.exitsRead`, and `drivePasses` clears it after the planning loop.
  The docs of `exitsRead`, `collectExits` and `passTrigger.Advanced` say so.
  A kept exit does not bring the next tick forward.
  It changes the outcome only when a watch event or another pass exit wakes the loop before the probe interval ends.
- F4: a resume case in `internal/dobbyengine/parked_test.go` and a first-pass case in `internal/dobbyengine/passes_test.go`, plus the history-only row above.
- F6: `_lym/landing/summary.md` says the before figure was observed and no after figure was measured, and its Tests section names the new cases.
  `lym loom validate-description` passes.
- F7: the `nextWait` doc names a wake; its parameter, the caller's variable and the `TestNextWait` field and row name follow.
- F2: an empty commit with the `Root-Cause:` trailer.

Commits: `0a0b89650` (F1, F3, F4, F5, F7, F8), `534ecc59e` (F2), `4a3619b99` (F3 doc), `9b43c1b25` (F7 doc wrapping).
A comment check after the round found one line of the `nextWait` doc wrapped inside a sentence;
`9b43c1b25` rewrites it as one sentence per line, with no code change.
`lym gate test ./internal/dobbyengine` passed after the last change.

### Red checks

Each break was run through `lym gate test --tier 0` and then restored.

| Test | Break | Failure |
| --- | --- | --- |
| `ARefusedContinuePassStartsTheFullPassAtOnce` | refused-continue arm removed | continue flags `[true]`, want `[true false]` |
| `AFailedPassThatMovedTheRunOnStartsNone` | exit-code-0 guard removed | `[false false]`, want `[false]` |
| `APassThatOnlyGrewTheHistoryStartsTheNextAtOnce` | history-length comparison removed | `[false]`, want three passes |
| `AnExitChannelClosedWithoutAnExitWakesTheLoopAsAFailedPass` | `awaitWake` reads a closed channel as delivered | failing passes 0, want 1 |
| `TestParkedRuns` resume case, `StayedWhereItStood` | resume flight records no snapshot | one continue pass, want none |
| `TestDrivePasses_ExitHandling` first-pass case | first-pass exits left out of `exitsRead` | only the first pass spawned |
| every `TestRun_PassExitWakesTheLoop` row, for the wait assertion | one-second floor never waited | waits `[]`, want one or two of 1 s |
| `TestParkedRuns` resume case, `MovedOn` | `Advanced` never set | no pass, want 1 |

The `TestNextWait` change is a rename only.

## Self-check

- fix-code-correctness, LOW (a kept exit does not bring the next tick forward): disputed, every fix worse.
  An earlier tick after a failed one would rerun the whole failing tick under the probe interval,
  while the loop shortens its wait below that only for a watch event or a pass exit (`internal/dobbyengine/loop.go:690`).
- fix-consistency, LOW (`passTrigger.Advanced` doc stale): fixed.
- fix-proposal, LOW (the same stale doc): fixed, in the same change.
- fix-affected-set: no findings.

## Disputed

No review finding was disputed.

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this session.
