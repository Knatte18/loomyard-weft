---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Line 80 does not say the agent releases each task bar a `feature` task: the release prompt also keeps a task a draft on an operator hold or a live project, and an override can withhold the release write. It says the agent releases them where the autonomy table and its rules allow, and that a `feature` task stays the operator's, which holds under either ruling on F4."
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The release clause is not omitted whenever no made task is a draft: a note still listed keeps its stored wait on the agent's task only through that clause, so the clause then names those notes alone. It is omitted when it would name nothing. Removed notes' waits are named only while a task is left a draft."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

- F1: `contracts/stencils/autonomy/autonomy-kind-triage.md` sets a released task's `depends_on` to every entry its notes name, and says which waiting notes stay notes.
- F2: `README.md` describes the release at `full` and which waiting notes the agent leaves out.
- F3: `internal/dobbyengine/doc_tenter.go` is deleted, and `internal/dobbyengine/doc.go` holds the two short tenter sections again, under the file-length cap.
- F5: `triageHandOnLine` asks release only of the agent's tasks still drafts; the doc comments of `triageHandOnLine` and `releaseClause` say so.
- F6: `triageTasksReleased` reports whether the board read, and the settle line says when it did not.
- F7: `internal/retrocli/cli.go` package doc.
- F8: `internal/heddleengine/glossary.md`, and the same description in `contracts/stencils/stencils.go` and `internal/agentname/agentname.go`.
- F9: `judgeTriageRelease` refuses a `depends_on` change on a task that is no longer a draft; the doc comments in `internal/boardengine` say so.

Tests red-checked, with `triageHandOnLine` listing every made task again:

- `TestTriageAgent/AReportThatDoesNotReadHandsTheLineOnAtTheDeadline`, which now reads the agent's task as released and expects no ask: failed on the posted line asking the release.
- `TestTriageAgent/AHandOnKeepsAListedNotesWaitOnTheAgentsTask`, which now expects the released task left out of the clause: failed on the posted line.

The break was restored and `git status` was clean afterwards.
The other rows of `TestTriageAgent` that ask a release now read the agent's task as a draft.

F6's board-did-not-read text and F9's refusal have no test.

The gate (`lym gate test --guards` over the changed Go packages) passed, and `lym loom lint-comments` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `contracts/stencils/stencils.go` and `internal/agentname/agentname.go` still describe the agent as drafting only: fixed.
- fix-code-consistency, LOW, the `releaseClause` doc comment no longer matches what `items` holds: fixed.
- fix-code-consistency, LOW, `README.md` overstates the release: fixed, merged with the fix-proposal finding below.
- fix-proposal, MEDIUM, `README.md` overstates the release: fixed.
- fix-proposal, LOW, the restored tenter policy section drops what an unapproved policy stops: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
