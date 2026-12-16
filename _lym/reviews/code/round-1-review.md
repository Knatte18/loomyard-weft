---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    location: contracts/stencils/autonomy/autonomy-kind-triage.md:16
    summary: The autonomy module's triage instruction to the orch still sets a released task's depends_on only from the items' waits and never says which waiting notes stay notes, so it disagrees with the changed role-triage.md.
    fix: "In contracts/stencils/autonomy/autonomy-kind-triage.md, line 16, change \"to every wait its notes' items name,\" to \"to every entry its notes' `depends_on` name, every wait its notes' items name,\" as contracts/orchrole/role-triage.md now words it. After line 3, add the grouping rule role-triage.md gained: \"A note whose `depends_on` names an open note stays a note; a note that waits on any other open entry is grouped like any other, and its task waits on that entry.\""
    origin: lens:code-affected-set
  - id: F2
    severity: MEDIUM
    class: consistency
    location: README.md:80
    summary: The README still says that at full the triage agent drafts tasks and the orch decides which to release, and that the agent leaves out every note that depends on another entry.
    fix: "In README.md, change line 80 to say that at `full` a triage agent makes tasks from the notes and releases each one itself, bar a `feature` task. Change line 83 to say that the triage agent leaves only a note that waits on another note out of these groups, and that a note waiting on a task becomes a task that carries that wait."
    origin: lens:code-affected-set
  - id: F3
    severity: MEDIUM
    class: consistency
    location: internal/dobbyengine/doc_tenter.go:1
    summary: The tenter policy watch and budget alerts sections moved out of the package doc into a file that holds no code, so go doc no longer renders them, and doc.go's login keep still says it runs right after the tenter budget alerts.
    fix: "Delete internal/dobbyengine/doc_tenter.go. In internal/dobbyengine/doc.go, before \"// The login keep:\", restore two short sections, \"The tenter policy watch:\" and \"The tenter budget alerts:\". Each keeps only what the step functions' doc comments lack. For the policy watch, that is the prime-only wiring, its place right after the archive tag expiry, and that running sessions keep the policy approved at their start, with the line naming the operator's approval. For the budget alerts, that is their place right after the policy watch, the events file under network.proxy.events, what the line names with the 253-byte host cut, and the one line per session_bytes and daily_bytes event. The detail already in the doc comments of watchTenterPolicy (internal/dobbyengine/tenterpolicy.go:28) and alertTenterBudgets (internal/dobbyengine/tenterbudget.go:87) stays there and is not repeated. doc.go now holds 976 lines, so the restored text must keep it at 1000 lines or fewer."
    origin: handler
  - id: F4
    severity: MEDIUM
    class: decision
    location: internal/dobbyengine/triageagent.go:87
    summary: The release write keeps a task that stays in a project other than a done project, a beam or the bundled-fixes project a draft for the draft offer, a standing hand-off the goal's sole feature exception does not allow.
    fix: "Leave the code in place and defer this finding to the run's parent. The parent rules whether the project exception in triageAgentReleaseWrite stands, as the change description's Design decisions record it, or files a board note for a task that releases such a task too. The operator-hold exception follows the release-draft row's own text and is not part of this finding."
    origin: lens:code-scope
  - id: F5
    severity: LOW
    class: design
    location: internal/dobbyengine/triageagent.go:573
    summary: With the release write open, a hand-on asks the orch to release every task the agent made, already released ones included, against the docs' "tasks still drafts", and the function's doc comment still says the orch releases the agent's tasks.
    fix: "In triageHandOnLine, when agent.Releases is set, list in the release clause only the tasks of made that the board reads as draft, from the same Deps.Tasks read triageAgentBoardWrites makes, for example by having triageAgentBoardWrites also return the made slugs whose Status is boardengine.StatusDraft. Omit the release clause when none is left a draft. Change the doc comment line at triageagent.go:569 to \"Where the agent held the release write, it asks for the release of each task the agent left a draft.\" In TestTriageAgent's hand-on row (triageagent_test.go:243), give alpha a draft status in f.entries for that row so it still expects the ask, or expect no ask when alpha reads released. It is unverified that the row still fails once the filter is removed."
    origin: lens:code-correctness
  - id: F6
    severity: LOW
    class: design
    location: internal/dobbyengine/triageagent.go:476
    summary: "When the board does not read, or Deps.Tasks is nil, triageTasksReleased returns nil and the settle line tells the orch \"tasks released: none\", stating as fact what was not read."
    fix: "Make triageTasksReleased also report whether the board read, for example as ([]string, bool). At triageagent.go:421, append \"; tasks released: the board did not read\" when it did not, and the listOrNone text only when it did."
    origin: lens:code-correctness
  - id: F7
    severity: LOW
    class: consistency
    location: internal/retrocli/cli.go:10
    summary: The package doc still says the triage agent's strand is bounded to its record's two writes, while the record can now open a release write.
    fix: "In internal/retrocli/cli.go, line 10, change \"bounded to its record's two writes\" to \"bounded to the writes its record opens\"."
    origin: lens:code-affected-set
  - id: F8
    severity: LOW
    class: consistency
    location: internal/heddleengine/glossary.md:17
    summary: The glossary's triage agent entry still says it bundles notes into draft tasks and hands the rest to the orch, with no word that it releases its tasks where the release-draft row gives the release.
    fix: "In internal/heddleengine/glossary.md, line 17, change \"which bundles the notes into draft darn or motif tasks or marks a note `triage_skip`\" to \"which bundles the notes into darn or motif tasks, releasing them where the `release-draft` row gives the release, or marks a note `triage_skip`\"."
    origin: lens:code-affected-set
  - id: F9
    severity: NIT
    class: design
    location: internal/boardengine/triageguard.go:259
    summary: The release write lets the strand change the depends_on of any task of its listing at any status, while triageWrites and the doc describe it as a write on a task the strand made.
    fix: "In judgeTriageRelease, refuse a depends_on change unless prior is a draft, with the way forward \"leave a task that is no longer a draft as it stands\", so the write matches its description. Otherwise, change triageWrites and the boardengine doc.go triage section to say the write sets the depends_on of a task of the listing."
    origin: lens:code-correctness
---

### [MEDIUM] Autonomy triage instruction disagrees with the changed triage role

**Location:** contracts/stencils/autonomy/autonomy-kind-triage.md:16
**Issue:** This stencil is the autonomy module's triage instruction to the orch, and it repeats the release rules of `contracts/orchrole/role-triage.md`.
The diff changed the role's set-deps rule to take every entry the notes' `depends_on` name, and added that only a note waiting on a note stays a note.
The stencil got neither change.
An orch acting on this instruction releases a task made from a waiting note without that wait.

### [MEDIUM] README still describes the old triage at full

**Location:** README.md:80
**Issue:** Line 80 says the triage agent drafts tasks and the orch decides which to release.
Line 83 says the agent leaves out a note that depends on another entry.
At full, the diff has the agent release its own tasks and leave out only a note that waits on a note.

### [MEDIUM] Tenter doc move takes content out of the package doc

**Location:** internal/dobbyengine/doc_tenter.go:1
**Issue:** To keep `doc.go` under the file-length cap, commit 7ed111d7 moved the tenter sections into a file-level comment of a file with no code.
`go doc` renders only the package comment, so these sections no longer appear in the package documentation.
The login keep in `doc.go` still runs "right after the tenter budget alerts", a section the package doc no longer holds.
The file header also describes steps implemented in `tenterpolicy.go` and `tenterbudget.go`, not anything in this file.
Most of the detail already sits in the doc comments of `watchTenterPolicy` and `alertTenterBudgets`.

### [MEDIUM] Release write keeps a project's tasks drafts

**Location:** internal/dobbyengine/triageagent.go:87
**Issue:** The goal allows only the `feature` exception and says a triaged note ends as a released task with no hand-off that can stand.
The prompt also keeps a task in a project other than a done project, a beam or the bundled-fixes project a draft, for the draft offer to release.
The change description records this as the writer's design decision, and no ruling covers it, so the parent decides it.

### [LOW] Hand-on asks to release tasks the agent already released

**Location:** internal/dobbyengine/triageagent.go:573
**Issue:** With `agent.Releases` set, the release clause lists every task in `made` with no status check.
In the test fake, `alpha` already reads released, yet the hand-on row expects the ask for `alpha`.
`internal/dobbyengine/doc.go` and `docs/overview.md` say a hand-on asks only for the tasks still drafts.
The role's "Release only a task that is still a draft" limits the harm.
The doc comment at line 569 still says the orch releases the agent's tasks, which `Releases` no longer means.

### [LOW] Settle line reports no releases when the board did not read

**Location:** internal/dobbyengine/triageagent.go:476
**Issue:** A failed or absent board read returns nil, which renders as "tasks released: none".
The failure goes only to the log, so the orch reads that nothing was released when the agent may have released every task.

### [LOW] retrocli package doc names the strand's two writes

**Location:** internal/retrocli/cli.go:10
**Issue:** The diff reworded boardengine to "the writes its record opens", but this sentence still says "two writes", and the record can now open a third.

### [LOW] Glossary triage agent entry omits the release

**Location:** internal/heddleengine/glossary.md:17
**Issue:** The entry still describes draft tasks only, with the rest handed to the orch.

### [NIT] Release write's depends_on reach is wider than described

**Location:** internal/boardengine/triageguard.go:259
**Issue:** The `"depends_on", "released"` case has no status or origin check.
The strand may therefore rewrite the waits of a listed task that is already released or running, or one another writer made from a listed note.
`triageWrites` describes the release write as acting on "a task it made".

## Rejected

- The `release-draft` cell at full stays `orch` while the triage agent releases: the agent stands in for the orch under `triage-agent-start`, and the goal asks the rows' texts to say so with cells unchanged at off and halts. That makes this no autonomy-table violation.
- Merge danger `two-way`: `TriageRecord.Releases` is an omitempty field, so an older reader ignores it and refuses the release write. A changed meaning of `TriageAgentState.Releases` across an upgrade leaves drafts for the draft offer, which loses no data.
- No test for a made task still a draft in the `tasks released:` filter: a single uncovered case, and no finding under the rubric's test economy.

## Focus departures

None. Each focus entry was reached:
- The guard at full, off and halts.
- The agent's depends_on and release, with the feature exception.
- The rows, role, dobby doc and overview against the code.
- The mail asking nothing, and the hand-on in F5.
- The doc move in F3.
- The tests, with both asked-for cases covered by `PromoteOfANoteWaitingOnATask`, `MergeCarryingAFoldedNotesWait` and `ReleaseOfAFeatureTask`.
