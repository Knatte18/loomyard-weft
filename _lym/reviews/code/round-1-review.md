---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/goalview.go#goalStateText
    summary: "An approved goal project inside another approved project whose budget is used up or stalled is marked \"working towards it\", although every start under it but a front task's is refused."
    fix: "In internal/boardengine/goalview.go, give goalViewOf and goalStateText a `goals Goals` parameter beside `parks`. In goalStateText, after the loop over the project's own UsedUpLimits, loop over `goals.approvedAbove(project.Slug)`, which excludes the project itself, and for each project above with `len(UsedUpLimits(above, now)) > 0` append the stop `\"the budget of \" + above.Slug`. Pass `b.goals` at the three calls on boardView (fileHeader and projectSection in render.go, viewProjects in view.go) and the local `goals` in ListTasksBrief in brieftask.go; both are built by NewGoals over every entry. Say in goalStateText's doc comment that a limit of an approved goal above the project stops it too. The finding is no coverage gap of a critical case, so it asks for no new test."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/goalview.go#goalStateText
    summary: "The mark reads \"stopped by the limit on evaluations, 5 of 5\" from the moment the last allowed run or evaluation starts, while that run still works and an evaluation may yet settle the goal as reached."
    fix: "In goalStateText in internal/boardengine/goalview.go, with the `goals Goals` parameter F1 adds, end a \"stopped by …\" text with \", and its running tasks still land\" while an entry of kind KindTask that `goals.under(slug, project.Slug)` holds has a status IsRunStatus accepts. Put the question in a small method on Goals that ranges over g.bySlug, as workWaits in goalround.go does. IsRunStatus also accepts a halted run, which policy counts as not ended, so that is right here. Keep the words for a project with no such task as they are, since TestStandingOf asserts them. Update docs/overview.md only if its list of states no longer holds. No new test is asked for."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/render.go#renderedLine
    summary: "The project's page dates only \"every age below\", but the hours used, and an hours figure in the mark, now stand above that line and are no age, so the page does not state when they were read."
    fix: "In renderedLine in internal/boardengine/render.go, replace \"; every age below is as of then.\" with \"; every age and the hours used on this page are as of then.\". The line serves README.md and every project file, and the new wording holds in both. A search of the Go and markdown files found the old wording nowhere but in renderedLine, so no test or doc needs a change."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/goal_test.go:1
    summary: "The file header of goal_test.go and the comment of stepProjectGoal in internal/boardcli/verbs_test.go no longer cover what their tests check: the rendered board files, and the mark in the text listing."
    fix: "In internal/boardengine/goal_test.go, extend the header's list so it also names how the board files show the goal, as the header of goalevaluation_test.go does. In internal/boardcli/verbs_test.go, extend the comment of stepProjectGoal so it also says that `list --text` marks the goal as not approved yet before the approval."
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: internal/boardengine/brieftask.go:35
    summary: "The comment of BriefTask.GoalMark explains the field through another type, GoalView, which scribe:code-quality forbids, and does not say what the field tells the reader."
    fix: "In internal/boardengine/brieftask.go, replace the comment with: \"GoalMark says in plain words where a goal project's goal stands, and is empty for every other entry.\""
---

The diff makes the change the board entry asks for.
The README, the project's file, `lym board list --text` and the hub view all carry the mark, nested and done projects included.
The goal, the counts, the checks and the budget stand where the entry places them.
Nothing is stored, a goal form that cannot be read shows its fault, and a project with no goal gets the lines it had before.

`lym gate test ./internal/boardengine ./internal/boardcli ./internal/hubview` passed on this tree in `tier0`:
1814 tests discovered, 1805 passed, none failed and 9 skipped.
No page was opened in a browser, so the look of `board.html` and the hub view is unchecked.

### [MEDIUM] A used-up budget above a goal project is missing from its mark

**Location:** `internal/boardengine/goalview.go#goalStateText`

**Issue:** `goalStateText` reads the project's own `UsedUpLimits` and the park it stands under, an inherited one included.
It reads no budget above the project.
`Goals.StartRefusal` in `goalbudget.go` loops over `approvedAbove(task.Slug)`, and refuses a start when any project there has used up a limit.
`ApproveGoal` does not refuse a goal inside another approved project.
So with `outer` at 30 of 30 runs, and `inner` approved under it at 0 of 10, every start in `inner` but a front task's is refused while its mark says `working towards it`.
The entry asks the mark to say that the goal is stopped, and by what.

### [LOW] The mark says the work has stopped while the last allowed run still works

**Location:** `internal/boardengine/goalview.go#goalStateText`

**Issue:** `countGoalRun` counts a run when it starts, and `UsedUpLimits` lists a limit as soon as the use equals it.
The last allowed evaluation therefore turns the mark to `stopped by the limit on evaluations, 5 of 5` while it runs, and it may then settle the goal as reached.
lym's own message for this state, in `tellReachedBudget` in `internal/dobbyengine/reachedbudget.go`, says "its running tasks land, and no new one starts".
The mark leaves out the first half.

### [LOW] The page's render time does not cover the hours used

**Location:** `internal/boardengine/render.go#renderedLine`

**Issue:** `fileHeader` puts the goal's lines, the budget used among them, above `renderedLine`, which says "every age below is as of then".
The entry rests on the page stating the time the hours are taken at.
Two lenses reported this.

### [NIT] Two test comments leave out what their tests now check

**Location:** `internal/boardengine/goal_test.go:1`

**Issue:** `TestParseGoal` now also renders the board and checks `README.md` and the project's file, and the file header does not say so.
`stepProjectGoal` in `internal/boardcli/verbs_test.go` now checks the text listing, and its comment does not say so.
The header of `goalevaluation_test.go` was updated for the same kind of change.

### [NIT] A field's comment names another type instead of its meaning

**Location:** `internal/boardengine/brieftask.go:35`

**Issue:** The comment reads "GoalMark is the Mark of a goal project's GoalView".
`scribe:code-quality` lets a docstring name no other symbol, and the reader has to look `GoalView` up to learn what the field says.

## Rejected

- A done goal project shows only its mark in the hub view (code-scope, LOW): the entry places the goal under a project's heading, and a done project has a row and no heading there. `docs/hub-view.md` states this, and the project's own file shows the rest.
- After a withdrawn approval, the page shows the old answers beside `not approved yet`: `StandingOf` gives `lym board goal` the same answers, and the entry takes everything from what that verb reads.
- The hours used go on growing once a project is done or its goal reached: `lym board goal` counts them the same way.
- A project that uses `## Goal` for free text shows as a form that cannot be read: `lym board policy goal` reserves that heading, and the entry asks for the fault to show. The code-scope lens found no such project on this hub's board.
- `board.html` shows the count but not each check: the entry names four places and this page is not among them.
- No test covers a park in the mark, or the goal in `board.html`: neither broke before, and neither is critical in the test-economy rule's sense.
