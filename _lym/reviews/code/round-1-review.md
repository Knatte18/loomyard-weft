---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/checklist.go:44
    summary: "The running fallback `running <row>, waiting on no gate, lock, verify or agent` says no agent while the row's agent is mid-turn, since no hook input records a working agent"
    fix: "In internal/loomcli/checklist.go, change checklistNoWaitSource to `waiting on no gate, lock or verify`, the waits reviewWaitingFor's gate, parent-lock and verify hooks do report. Then make the same wording change in four places: the `checklist` help text (`runs while it waits on no gate, lock or verify`), the checklistWaitLine doc comment line (`waits on no gate, lock or verify`), every `running <row>, waiting on no gate, lock, verify or agent` expectation in TestRenderChecklist in internal/loomcli/checklist_test.go, and _lym/landing/summary.md. In the summary, also replace the claim that the hook covers every wait `lym loom status` knows of with one saying that it covers gate-slot, parent-lock, verify and shuttle gate or background-shell waits. Never claim the agent is idle: shuttle's WaitMarker kinds are only `gate <entry>`, `background shells` and `held` (internal/shuttleengine/waitmark.go:37), so an agent working its turn writes no marker."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomcli/checklist.go#checklistPoll
    summary: "The Root-Cause trailer names the rendering, not why the pane's hook gave no note while `lym loom status` gave `Finalize: verify running 30s`; both call reviewWaitingFor on a lymcwd.Resolve'd location, and if the pane's hook returned an empty note, the observed case still draws a false line"
    fix: "Trace the observed divergence. Compare checklistPoll's inputs with the status verb's: the location from lymcwd.Resolve(cwd) in checklistCmd against c.location in arm.go:479, shedrun.StatusFile(location, shedrun.SelfRunID) against spec.StatusPath, and the verify marker path from verifytree.NewPaths(loc.WorktreePath(), verifytree.Dir(loc.AnchorPath())). Also check whether a checklist strand running a build older than the hook's wiring can persist past bootstrap. If the dropped hook error was the cause, show it with a test row in TestChecklistPoll_WaitLineKeepsTheNoteText that reproduces the verify-marker case, and reword the Root-Cause trailer of a new commit to name that error path. If a divergence in inputs was the cause, fix that wiring so the pane's hook reads what status reads. Unverified: the observed run's records were not available to this review."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/checklist.go#checklistWaitLine
    summary: The wait-unreadable branch puts waitErr.Error() on the line verbatim, and a wrapped yaml.v3 decode error from verifytree.ReadMarker is multi-line, so the frame's last line splits
    fix: "In the StateRunning `waitErr != nil` case of checklistWaitLine, render the error as strings.Join(strings.Fields(waitErr.Error()), \" \") so the line stays one line (strings is already imported), and add a TestRenderChecklist row whose waitErr text holds a newline and whose expected last line is the flattened text."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/checklist.go:110
    summary: The checklist help text names only the full-reason and running-row wait-line forms, not the unreadable, paused and blocked-or-failed resume forms the diff adds
    fix: "Extend the help text sentence after `the wait line with the full reason the run waits` so it also says that a failed wait read is named, and that a paused, blocked or failed run with no wait text waits on a resume. Keep the wording F1 sets for the running row."
---

### [BLOCKING] Running fallback claims no agent while the agent works

**Location:** `internal/loomcli/checklist.go:44`, used by `checklistWaitLine`'s `StateRunning` fallback.

**Issue:** `reviewWaitingFor` chains gate-slot, parent-lock, verify and shuttle hooks, and shuttle's marker records only `gate <entry>`, `background shells` or `held` (`internal/shuttleengine/waitmark.go:35-43`).
An agent working its turn leaves no live marker, so the hook falls through to `noWait`, and the line tells the operator the run waits on no agent.
Every agent row gets this line, and the test rows pin it, for example `running Code-Bouncer, waiting on no gate, lock, verify or agent`.
That breaks the operator decision that the line must not mislead, and the entry's request to show the agent the row waits on.
The help text and the change description repeat the claim, and the description also says the hook covers every wait status knows of.
Code-scope's F1 and F3 and code-affected-set's finding 2 describe the same defect, so they are folded in here.

### [MEDIUM] Root cause of the observed case not traced

**Location:** `internal/loomcli/checklist.go#checklistPoll`

**Issue:** The board entry's example is a Finalize run whose pane said `waiting on nothing` while `lym loom status` gave a verify note.
Both paths build their hook through `reviewWaitingFor`.
The range changes how an empty note or an error renders, but it does not show which of the two the pane got.
If the pane's hook returned an error, the new `wait unreadable` line exposes it.
If it returned an empty note, the observed case now reads `running Finalize, waiting on no gate, lock, verify or agent`, which is still false while a verify runs.
The `Root-Cause:` trailer describes the rendering branches, the symptom, and the change description presents the error path as the explanation without evidence.

### [LOW] Multi-line hook error breaks the one-line wait line

**Location:** `internal/loomcli/checklist.go#checklistWaitLine`

**Issue:** `verifytree.ReadMarker` wraps `yaml.Unmarshal` errors (`internal/verifytree/marker.go:56-57`), and a yaml.v3 type error spans lines.
`statuspane` joins frame lines with newlines and draws them raw, so the wait line then fills several terminal lines.

### [NIT] Help text leaves out the new wait-line forms

**Location:** `internal/loomcli/checklist.go:110`

**Issue:** The `Long` text describes the wait line as the full reason or the running row.
The forms for a failed read and for a paused, blocked or failed resume are missing.

## Rejected

- code-tests LOW, no cancelled-run row: a cancelled run already fell through to `waiting on nothing` before the range, so the diff adds no behaviour there, and the rubric's coverage bullet covers added behaviour only.
- code-scope F2, observed case not reached: kept as handler finding F2, which also names the trailer.
- code-scope F3, row named but not what it does: folded into F1. The status file records only the row name as the activity, so the fix names the row and the waits the code can verify.
- code-affected-set finding 2, help text and summary repeat the agent claim: folded into F1's fix.
