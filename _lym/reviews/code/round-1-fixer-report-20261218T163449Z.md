---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The review proposed a new daemon field naming the restarting strand, set before endTriageAgent and cleared once the record is removed. The fix keys on agent.Ended instead. endTriageAgent is the only writer of Ended (grep of internal/dobbyengine and internal/triageagent), so an ended record with no report before its deadline can only come from a restart already begun, and the key also survives a dobby restart, which an in-memory field does not."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, round 1

## Changes

- F1, commit `7826ce279`: `TriageAgentDeps.LineUndelivered` returns a `TriageLineReading` with `Taken` and `Idle`.
  `runnerAgentShuttle.LineUndelivered` in `internal/beamcli/dobbyagents.go` fills it from `PromptTaken` and `SessionIdle`.
  `restartUndeliveredTriageAgent` resets the restart count only on a taken line; an untaken line on a session that is not idle clears only the grace.
- F2, same commit: `restartUndeliveredTriageAgent` finishes a restart already begun, before any reading, when the record is `Ended`.
  The finish is the new `finishUndeliveredRestart`, which the first-time restart also calls.
  Fixed differently: see the disposition's reason.
- F1 and F2 test: `AnAgentWhoseLineNeverReachedItsIdleSessionIsRestartedTwice` in `internal/dobbyengine/triageagent_test.go` marks the record ended to stand for an interrupted restart, then reads a held session between restarts.
  The fake's `undelivered` bool became a `reading` of the new type.
- F3, commit `d37f17891`: `Runner.PromptTaken` reads the events file and fails on a read error or an offset past its end.
  It matches the turn start on the bytes read, through the new `turnStartMatchedIn` and `promptTurnMatch` in `internal/shuttleengine/sendsignals.go`.
  `promptTurnStartedSince` keeps its signature and behaviour for `run.go`.
- F4, commit `de154d272`: `internal/dobbyengine/doc.go` names the restart in the triage-agent section.
  Two other pairs of lines in the file were merged, so the file stays at 1000 lines.
- F5: `_lym/landing/summary.md` states why the check covers every triage agent.
  `lym loom validate-description` answers ok.
  The file is under `_lym`, so it is not committed.

Red-checks, each by `lym gate test --tier 0 ./internal/dobbyengine -- -run TestTriageAgent/AnAgentWhoseLineNeverReachedItsIdleSessionIsRestartedTwice`:
- With the held branch also resetting the count, the test failed: "past two restarts: starts 5 ... want 3 and strand-1 alone".
- With the `Ended` branch removed, the test failed: "after the interrupted restart: starts 2 ... want 3 and strand-1 alone".
- Both breaks were restored; `git diff` showed the intended text alone, and the committed tree passed `TestTriageAgent` (30 passed).

The full `lym gate test --guards ./internal/dobbyengine ./internal/beamcli ./internal/shuttleengine` passed before the commits.
`lym loom lint-comments --base f2383044342cdb68ad5cf5f7a0632bd26112a2ba` answers ok.

## Self-check

- fix-code-correctness: returned no findings.
- fix-code-consistency: returned no findings.
- fix-proposal, LOW: an offset past the events file's end is now a permanent error in `PromptTaken`, while other readers of the offset clamp it.
  Disposition: fixed as proposed, no further change.
  The review asked for exactly this error, the doc comment states it, and the fork names it a trade-off rather than a defect.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
