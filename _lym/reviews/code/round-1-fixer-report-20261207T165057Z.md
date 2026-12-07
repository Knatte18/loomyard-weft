---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "A refused rerun prints no summary line, where the proposal printed the first attempt's. The budget re-run path goes on after a refusal and a later tier builds again, so the exit 134 line would be read as the call's failure, the defect the finding names."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "No new stand-in mode: the existing helperBuildExitEnv=134 already makes every shared build exit 134."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Code-Review round 1 — fixer report

## Changes

- F1: `runBuild` prints the build summary line once, for the run whose exit decides; `buildAttempt` carries the record.
- F2: `runBuildOnce` reads the exit through `gaterun.TierExitCode`.
  Whether the platform shell execs the last command was not checked: `TierExitCode` gives the crash code when it does and the shell's own code when it does not.
- F3: a refused rerun sets `buildDone` back to false, and the `runBuild` doc says so.
- F4: the package doc no longer says the build is not rerun, and its slot bound counts the rerun.
- F5: the live-flow step also drives a build that crashes twice.
- F7: `docs/overview.md` and `docs/dotnet-hub.md` name the crash rerun, as do `pattern/PATTERN-gate-slot.md`, the `gate.yaml` template and the `BuildStep` and `SharedBuild` docs.
- F8: the `RunRecord.Rerun` doc names the shared build's rerun.
- F9: the change description says the crash was seen once and the same tree passed later; its Tests section covers the new assertions.

## Red-check

`TestGateTest_LiveFlowsOverOneHub`, tier1, on the farm.
With a summary line also printed in `runBuildOnce` and a rerun's failure treated as a pass, the step failed on the summary-line count, on the twice-crashed exit (0) and on the missing blocked record.
Both breaks were restored and `git diff` was empty.
It passed 27 of 27 before the breaks.
`./internal/gateslot` passed 424 of 424 at tier1 after the last edits.
The last commit changes only comments and docs in `internal/gatecli`, which was vetted and not retested.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, the package doc's slot bound for the build: fixed.
- fix-consistency, LOW, `runBuild` doc on a refused rerun: fixed.
- fix-consistency, LOW, "sometimes aborts" in the change description: fixed.
- fix-consistency, LOW, the change description's Tests bullet: fixed.
- fix-proposal, LOW, other recurrence and host claims in the change description: fixed-differently.
  "sometimes" and "intermittent" are reworded.
  The test's "host's dotnet crashed" message and the twice-crash design line stay, since both describe behaviour and claim nothing about the reported incident.
- fix-affected-set, LOW, `pattern/PATTERN-gate-slot.md`: fixed.
- fix-affected-set, LOW, the `gate.yaml` template and the Go field docs: fixed.

## Disputed

## Deferred

## Rulings
