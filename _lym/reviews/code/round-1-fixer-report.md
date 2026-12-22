---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The premise holds, but the two causes the fix names are not all: fillFromTranscripts also leaves the cost unknown when the transcripts cannot be located or read (internal/shedadapters/sessionusage.go:56), so the warning, the help text, the package docs and the change description name three causes."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Code review round 1: fixer report

## What changed

- **F1** (`4c644c23b`): added `Runner.StopFinishedStrand` in `internal/shuttleengine/stop.go`, and `gatefixer.FinishedStopper` with `gatefixer.StopEnded`, which `gatefixer.Await` and `awaitTerminal` now call.
  `reportStoppedSession` took the outcome as a parameter and is renamed `reportRecordedSession`.
  The brokered branch only stops the strand, as the fix asked: how the host reports a brokered run of these kinds is still unread, and no doc claims it.
  - Red-checked with `recordFinish`'s report and the capability branch of `StopEnded` removed:
    `TestRunner_SessionEnd/FinishedRunIsReportedDone` got no session end,
    the `TestAwait` rows got no stop as ended runs,
    and the landed-report row of `TestRecoverBatch_SecondCall` got no session end.
- **F2** (`5687888c8`): added `shedrun.ReadSessionUsage`, and `UsageRecorder` keeps the earlier of the two starts.
  - Red-checked with the assignment removed: `TestUsageRecorder/EarlierRecordedStartIsKept` got 09:00 instead of 08:00.
- **F3, F5, F6** (`22bc27443`): the warning, the `cost` help text and the `reportengine` package docs name the causes of an unknown cost (F3).
  `_lym/landing/summary.md` got the warning's causes (F3), the gap in the report's hours (F5) and `**Blast radius:** shuttle` (F6).
  `lym loom validate-description` passes, and the `_lym` edit is not committed by this round.
- **F4** (`97a70223d`): one line in `docs/overview.md`.
- **Self-check fix** (`1c1d5c13a`): the reclaim, respawn and recovery-removal stops of webster's recovery and fixer strands go through `StopEnded`.
  - Red-checked with `listedStopper.StopStrand` calling `StopStrand` again: `TestRemoveRecoveryStrands` got no stop as ended runs.
    The reclaim and respawn sites in `runlevel.go` and `beginbatch.go` have no assertion of their own.

`lym gate test --guards` passed over the changed packages of each commit.

## Self-check

- fix-code-correctness: no findings. Its note on the reclaim paths is the consistency finding below.
- fix-code-consistency, LOW, finished helpers stopped by a reclaim path stay unrecorded: fixed (`1c1d5c13a`).
  Master's strand keeps `StopStrand`, since a `Wait` finalizes that run.
- fix-proposal, LOW, a helper's usage is read when its file appears, before its turn has ended, so its closing message can be missing from the counts: deferred.
  The premise holds from the code: `gatefixer.Await` and `awaitTerminal` end on the reply or report file alone. The timing was not observed.
  Closing it needs both waits to hold a finished helper until its turn ends, within a bound, before stopping it.
  That delays every recovery and fixer result and adds a hang case, a tradeoff for the run's parent to decide.
  The effect is a somewhat low cost figure for these sessions.

## Disputed

None.

## Deferred

No review finding. The one deferred self-check finding is under Self-check.

## Handed to the parent

None.

## Rulings

None.
