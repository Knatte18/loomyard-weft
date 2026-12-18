---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

F2 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- F1, `internal/dobbyengine/triageagent_test.go` and new `internal/shuttleengine/startprompt_test.go`:
  - The restart subtest ends with a taken reading and then idle readings, and asserts a fourth start and a stop of `strand-3`: the taken reading reset the count.
  - New subtest `AnAgentWhoseLineWasTakenIsNeverRestarted` asserts one start and no stop over ten ticks of a `Taken` and `Idle` reading.
  - New table test `TestRunner_PromptTaken` has rows for an empty prompt line, the prompt line's turn start, another instruction alone, the prompt line's turn start before the offset, and an offset past the end.
  - Red-checks, each by breaking the code, running the one test through `lym gate test --tier 0` with a `-run` filter, then restoring and checking `git diff` was empty:
    - `case reading.Taken:` made never true: `TestTriageAgent/AnAgentWhoseLineWasTakenIsNeverRestarted` and `.../AnAgentWhoseLineNeverReachedItsIdleSessionIsRestartedTwice` failed.
    - The taken reading's restart-count reset dropped: the restart subtest failed.
    - `promptTurnMatch` in `PromptTaken` replaced by a match of any turn start: `TestRunner_PromptTaken/a_turn_start_of_another_instruction_alone_reads_untaken` failed.
- F3, `internal/beamcli/dobbyagents.go`: `LineUndelivered` returns `Idle: probe.Idle || probe.Draft`.
  The doc comments of `LineUndelivered` (both), `TriageLineReading.Idle`, `restartUndeliveredTriageAgent`, `loop.go`, `internal/dobbyengine/doc.go` (net-zero lines) and `docs/overview.md` name a session holding a draft as counting as idle.
  The unverified question of a draft other than the prompt line is not answerable from `IdleProbe`, which carries the `Draft` flag and no text, so any draft counts.
- F4, `internal/dobbyengine/triageagent.go`: `finishUndeliveredRestart` calls `stepFailed(&d.triageAgentFailures, ..., "", nil)` once its writes succeed.
- F5, `docs/overview.md`: a sentence after the hand-on passage says the dobby ends an agent whose session never started its line, removes its record with its notes unmarked, and does so a capped number of times.
- F6, `internal/dobbyengine/triageagent.go` and `loop.go`: the new `triageCapLoggedStrand` field makes the past-the-cap line log once per strand.
- F7, `internal/dobbyengine/triageagent.go`: the doc comment of `restartUndeliveredTriageAgent` no longer names other symbols or restates the owed-line rule.

The gate (`lym gate test --guards` over `internal/dobbyengine`, `internal/beamcli` and `internal/shuttleengine`) passed before the commits and again over `internal/dobbyengine` after the last one.
`lym loom lint-comments --base f23830443` reported no finding.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: docs and the `loop.go` comment said "idle session" and omitted the draft case; `fixed`, reworded in `doc.go`, `docs/overview.md` and `loop.go`.
- fix-proposal, LOW: F3 counts a draft that is not the prompt line, so an operator typing into an agent pane for two minutes could get the agent restarted; `disputed`, ground every fix worse (below).

## Disputed

- fix-proposal's LOW finding on F3, ground `every fix worse`: not counting a draft leaves the stuck-draft case F3 names unrestarted, and a narrower check needs the draft's text, which `IdleProbe` does not carry.
  The restart is capped, and a taken line never restarts.
  Evidence: `internal/shuttleengine/engine.go:696` (`Draft` is a flag with no text), `internal/shuttleengine/readiness.go:164`, `internal/beamcli/dobbyagents.go:60`.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
