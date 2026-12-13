---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/dobbyengine/triage.go#triageLine
    summary: "The arbiter ruling arbiter-r1-6f8c54 (choice b) is not built: settleTriageAgent in internal/dobbyengine/triageagent.go still sends its [dobby triage-agent] line batched or at once with no release ask and no waits, an escalated agent's hand-on asks no release of the agent's tasks, beam-template-triage-agent.md step 5 and role-triage.md line 37 still say the agent's drafts come back as the draft offer, and summary.md's design decision still states the agent's tasks keep the draft offer"
    fix: "Build what the ruling names. (1) In internal/dobbyengine/triageagent.go startTriageAgent, where orchReleases(listed) answers true, store on TriageAgentState a new field, such as Releases bool and Waits map[string]string (json tags, omitempty), holding each listed note's waits as releaseWaits words them over the notes older than it (sort listed by Created as triageItems does); store them at start, since Triage.Notes returns only entries still of kind note, so the notes the agent promoted are gone from it at settle. (2) In settleTriageAgent, where agent.Releases is true, skip the batched-delivery branch and post at once a [dobby triage-agent] line that names each task the agent made (triageSettleText's made map) with the stored waits of its notes, and asks the orch to release each one in the same step under role-triage.md's same-step rules, reusing releaseAsk. (3) In triageHandOnLine, where agent.Releases is true, append the same ask and waits for the tasks in made. (4) Change contracts/stencils/beam/beam-template-triage-agent.md step 5 so the agent still sets no depends_on and releases nothing, and the orch releases its tasks from the dobby's line where the release-draft row gives it the release; change contracts/orchrole/role-triage.md line 37 so the agent's drafts come back as the draft offer only where the line does not ask the release; mirror it in contracts/stencils/autonomy/autonomy-kind-triage.md. (5) Update the Design decisions bullet on the triage agent in _lym/landing/summary.md and the dobbyengine doc.go triage paragraph. (6) Add the release case as a row or assertion of the existing TestTriageAgent settle subtest rather than a new test. Wherever orchReleases answers false, keep the current settle and the draft offer. Unverified: the exact TestTriageAgent subtest that covers a settled agent's line; read internal/dobbyengine/triageagent_test.go first."
prior:
  - id: F1
    status: open
    answer: Ruled in scope by the parent; no commit of the range touches settleTriageAgent, triageHandOnLine's tail, the triage-agent stencil or role-triage.md's sentence on the agent's drafts, so it is carried as design.
  - id: F2
    status: resolved
    answer: triageNotes reads the bundled-fixes project's reading through bundledFixesReading, and orchReleases requires the release-draft row to read orch there for a line of two or more notes; an unread chain answers an unread reading, which reads operator.
  - id: F3
    status: resolved
    answer: Both stencils now leave a task in an ordinary project a draft with no depends_on, matching planOffers' onItsOwn rule.
  - id: F4
    status: resolved
    answer: Both stencils add each still open task released since the line was sent that shares a module label.
  - id: F5
    status: resolved
    answer: Both stencils drop a wait on a note that became no task or a task left a draft, and map a folded note to the bundle's task.
  - id: F6
    status: resolved
    answer: triageNotes skips a task that reaches the note's slug or its project over WaitEdges; a cycle through the bundled-fixes project or a merged bundle is left to the stencils' new cycle-drop sentence.
  - id: F7
    status: resolved
    answer: The Notes closure wraps the error as "load the board config for the notes' module labels", which the tick's "read the board's notes" log carries.
  - id: F8
    status: resolved
    answer: The OneNoteOfTheLineHeld row lists held with free at full; an any-note rule would answer true for free and fail the row.
---

### [MEDIUM] The triage agent's drafts still wait for the draft offer, against the arbiter's ruling

**Location:** `internal/dobbyengine/triage.go#triageLine`; the fix sites are `internal/dobbyengine/triageagent.go#settleTriageAgent`, `#startTriageAgent`, `#triageHandOnLine`, `contracts/stencils/beam/beam-template-triage-agent.md` step 5 and `contracts/orchrole/role-triage.md:37`.

**Issue:** The record's ruling `arbiter-r1-6f8c54` puts choice (b) in scope: where `orchReleases` answers true for the agent's listing, `settleTriageAgent` sends its `[dobby triage-agent]` line to the orch at once, never batched, naming each task the agent made with its waits and asking the release in the same step; an escalated agent's hand-on carries the same ask; the triage-agent stencil's step 5 and role-triage.md's sentence change to match.
None of the range's commits does any of it.
`settleTriageAgent` is unchanged and still takes the batched branch at `deliversBatchedAt`; `triageHandOnLine` asks release only for the tasks the orch makes, through `triageLine`; `startTriageAgent` passes `waits=false`, so no wait is computed for the agent's notes at all.
`role-triage.md:37` still reads that every draft task the agent made comes back as the draft offer, and step 5 of the agent's stencil still has the orch set depends_on and judge the release only through the offer.
At `full` the line goes to the triage agent wherever its seams exist, so the Goal's incident case, triaged drafts sitting unreleased at `full`, is untouched on the main path.
`summary.md`'s design decision that the agent's tasks still reach the orch as draft offers states the ruled-out choice (a).

## Focus answers

- `orchReleases` and the bundled-fixes project: no line asks a release the offer would leave to the operator.
  A lone note's task stays in its note's project, whose chain is the note's own.
  A bundle staying in the kept note's project reads that note's level; one moving to the bundled-fixes project is checked against `BundledFixesReading`, cells included, and an unread chain reads operator.
  Where the task's own inherited setting raises its level above the project's, the line keeps the draft offer, which is conservative, not a defect.
- The project rule: both stencils leave a task in a project other than a done project, a beam or the bundled-fixes project a draft with no depends_on, so `planOffers`' whole-project release, status and park checks stay with the offer.
  The stencils omit `planOffers`' case of a project slug the board lacks, which no promote produces.
- Waits read at line time: released-since tasks, notes that became no task or a kept draft, and notes folded into a bundle are each settled by the new sentences.
- `ModuleWaits` and cycles: a task reaching the note's slug or its project is dropped; a task waiting on the bundled-fixes project, or on a note folded into another, can still be named, and the stencils' cycle-drop sentence settles it at write time, so set-deps is not refused.
- Board config failure: `triageStep` fails with "read the board's notes: load the board config for the notes' module labels: …", and `triageHandOnLine` fails the hand-on under "read the board for the triage agent's hand-on", retried each tick; both name the cause.
  Proposal levels now depend on the board config loading too, a wider failure surface already raised and fixed as F7's wording.
- `intake_test.go`: `OneNoteOfTheLineHeld` fails under an any-note rule, since `free` reads orch.

## Rejected

- `planOffers`' switch to `boardengine.NewDependencies(tasks).WaitEdges()` and `boardengine.Reaches`: the edges match the removed loop, a project waiting on its task and project members and every other entry on its depends_on.
- `summary.md`'s Tests section names the subtest `AReleaseDraftCellAtOperatorKeepsTheDraftOffer`, while the test is `AReleaseDraftReadingAtOperatorKeepsTheDraftOffer`, and its claim that the board's cycle refusal is never reached overstates what the stencils' cycle-drop sentence admits; both are below the incremental round's BLOCKING bar.
- `TestHubIntakeDeps_ReadsTheBoard`'s doc says a note names the running task sharing its label, while `bug-task` stands released; below the bar.
