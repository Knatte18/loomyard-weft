---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1, commit `30ae490a1`: in `contracts/stencils/beam/beam-template-triage-agent.md`, the `outsider_text` refusal alone is settled as `waits`.
  A new line says a refusal because a note is parked or carries `depends_on` is one to escalate.
- F2 and F3, commit `1ef44b0fe` (one commit, since both change `triageagent.go`):
  - `daemon.triageHandOnPostedStrand` in `loop.go` holds the strand whose hand-on line has posted.
    `postTriageHandOn` skips the render and the post while it matches, and records the triage event right after the post, once.
    The field clears once `UpdateState` succeeds.
    I merged two comment lines of the failure-episode block to keep `loop.go` at 999 lines, and gave the field no comment line.
  - `startTriageAgent` calls `boardengine.RemoveTriageRecord` before `StartTriageRecord`, which clears a leftover record, one that does not decode included.
- F5, commit `d867ddcee`: `triageAgentShuttleFake.afterStart` and the subtest `AStateWriteThatFailsAfterTheStartStopsTheAgentAndPostsTheLine`.
  It swaps the state record for a directory after the launch, then asserts one triage line, `strand-1` stopped and no record.
  Red-check: with `d.endTriageAgent(agent)` removed from `startTriageAgent`'s failure branch, the subtest failed with `strands stopped []`.
  The line was restored, `git diff` showed only the intended change, and the package's tier0 run passed afterwards (1205 passed, 0 failed).
  The reviewer's unverified point, that the later `ReadState` calls in the same tick do not abort the test, held: they only log.
- F4, commit `d34dfa5c3`: `internal/reportcli/digest.go` names the triage agent in the `--important` help text and in the flag usage.
- F6: `_lym/landing/summary.md` reads `**Blast radius:** triage`; `lym loom validate-description` reports ok.
  The file is under `_lym` and has no commit of mine.

`lym loom lint-comments` reports ok.
The `lym gate test` runs of `./internal/dobbyengine`, `./internal/reportcli` and `./cmd/lym` passed at tier0.
A filter after `--` was taken as a package path and refused, so those runs covered the whole packages.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings; it left F2, F3, F5 and F6 unchecked, since their premises are single sites.

All four forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
