---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/dobbyengine/triageagent.go:89
    summary: The release write still tells the triage agent to leave a task in a live project a draft for the draft offer, which both rulings on this finding say to drop.
    fix: "In internal/dobbyengine/triageagent.go, delete from the constant triageAgentReleaseWrite the sentence on lines 89 and 90, \"A task that stays in a project other than a done project, a beam or the project `board.bundled_fixes_project` names stays a draft, since the autonomy module's draft offer releases it with its project. \". Keep the sentence before it, with the `feature` and operator-hold exceptions, and the \"First set the task's `depends_on`\" sentence after it. In _lym/landing/summary.md, under `## Design decisions`, delete the bullet that opens \"A task the agent leaves in a project other than a done project\", which the deletion makes false. Leave the orch's own project rule in contracts/orchrole/role-triage.md and contracts/stencils/autonomy/autonomy-kind-triage.md as it stands. Add no level check: a line lists notes of one resolved level, and triageReleases (internal/dobbyengine/triage.go:425) opens the release write only where the release-draft row gives the release at every note's level, and for two or more notes at the bundled-fixes project's too. The arbiter's ruling: \"delete from triageAgentReleaseWrite in internal/dobbyengine/triageagent.go the sentence that keeps a task in a project other than a done project, a beam or the bundled-fixes project a draft, so the agent releases such a task like any other; keep the feature and operator-hold exceptions\". The parent's ruling: \"Drop the project exception: the triage agent releases a task in any project whose chain resolves beam.autonomy to full; at another level it stays a draft.\""
prior:
  - id: F1
    status: resolved
    answer: "autonomy-kind-triage.md now sets depends_on to every entry the notes' depends_on name, and says which waiting notes stay notes."
  - id: F2
    status: resolved
    answer: "README.md says the agent releases its tasks where the autonomy table and its rules allow, that a feature task stays the operator's, and that only a note waiting on a note is left out. The wording also holds once the project exception is dropped."
  - id: F3
    status: resolved
    answer: "doc_tenter.go is gone, doc.go holds both short sections ahead of the login keep in 991 lines, and the detail left out stands in the doc comments of watchTenterPolicy and alertTenterBudgets and of the tenter budget types."
  - id: F4
    status: open
    answer: "The sentence still stands in triageAgentReleaseWrite. The rulings put its removal in scope, so it is carried as design."
  - id: F5
    status: resolved
    answer: "triageHandOnLine asks the release only of made tasks the board reads as drafts. The fixer's reason for keeping the clause for still listed notes holds, since their stored waits on the agent's tasks appear nowhere else in the line."
  - id: F6
    status: resolved
    answer: "triageTasksReleased reports whether the board read, and the settle line says when it did not."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: "judgeTriageRelease refuses a depends_on change on a task that is no longer a draft, naming its way forward."
---

### [MEDIUM] Release write still keeps a live project's tasks drafts

**Location:** internal/dobbyengine/triageagent.go:89
**Issue:** The goal's only exception to the release is the `feature` label, and the rulings on prior F4 drop the project exception.
The prompt text still holds it, so at `full` a task in a live project stands as a draft until the draft offer.
The change description still records the exception as a design decision.
The rulings' premise holds in the code.
`NoteView.Level` is the level the note's board chain resolves to, and both the triage line and the sweep line list notes of one level.
`triageReleases` opens the release write only where the row gives the release at that level, so deleting the sentence is enough.

## Checks

- `go vet` passes on `internal/dobbyengine`, `internal/boardengine` and `internal/retrocli`.
- `lym gate test ./internal/dobbyengine ./internal/boardengine` ran tier0: 2615 passed, 0 failed, 14 skipped.
- No new BLOCKING defect was found on the hunks the round 1 fixes changed.
