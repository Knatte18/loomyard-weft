---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed check on the created task's depends_on also refused a depends_on the strand sets, with the wrong `waits` advice (proposal lens). The check reads prior.DependsOn instead, so a note carrying depends_on is reported `waits` and a strand-set depends_on keeps the default refusal."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- F1 (`internal/boardengine/triageguard.go`): `judgeTriageCreate` refuses a listed note whose own `depends_on` is set and reports it `waits`.
  The test seeds the listed note `dependent` and adds the row `PromoteOfANoteCarryingDependsOn`; `DependsOnSet` keeps its original expectation.
  The change description's create-write bullet, `waits` sentence, Tests list and design decision now name `depends_on`.
- F2 (`internal/retrocli/cli.go`): `openBoard` wires `TriageListing` for a triage-role strand, and its doc comment and the package doc say so.
- F3 (`internal/boardcli/runsettings.go`): the doc comment of `refuseRunSettingsCaller` names the triage-role session as one that may.
- F4 (`pattern/PATTERN-lym-files.md`): the cache list names the triage agent's `beam/triage.json`.
- Commits: `boardengine`, `retrocli`, `boardcli` and `pattern` each have their own; the F1 and F3 follow-ups are later commits.
- Red-check: with the F1 check broken (`> 99`), `TestTriageStrandGuard/PromoteOfANoteCarryingDependsOn` failed with `write error = <nil>`.
  That run was on the first form of the check, which read the task's `depends_on`.
  The final form reads `prior.DependsOn`; its row passes under the gate, and the red-check was not repeated on it.
- F2's wiring has no test, as the intake wiring beside it has none.

## Self-check

- fix-code-correctness, LOW: no test covers the retro `openBoard` wiring. Not fixed: the intake wiring has none, and the rubric excludes a missing single-case test that guards no data loss.
- fix-consistency, LOW: the change description's other sections did not name `depends_on`. Fixed.
- fix-consistency, LOW: the retrocli package doc omitted the triage strand. Fixed.
- fix-proposal, LOW: the check refused a strand-set `depends_on` with the wrong advice. Fixed differently, as F1 above.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
