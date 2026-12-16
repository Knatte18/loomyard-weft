---
verdict: APPROVED
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/beamcli/dobbydeps.go#tearDownLeftover
    summary: "After a halted review's pair is removed, its batten run record still reads running at Run-Shed while the teardown has marked the board entry done; the run never reaches the done-run clear a landed review reaches, and the dobby keeps planning passes for it that the resume reconcile refuses"
    fix: "Two choices, since no in-process route clears a halted batten record today (internal/pairteardown/followup.go removeCancelledRunRecord deletes only a cancelled one, and internal/battencli exports no cancel). (a) Build the route: after a successful LeftoverHaltedReview removal in tearDownLeftover, settle the slug's batten run record so the run leaves the dobby's run list, for example a pairteardown step beside removeCancelledRunRecord that deletes and commits the record of a halted review whose pair it just removed, wired through Teardown.Run for a request that carries the halted-review case. Extend TestTearDownLeftovers_RemovesALandedACancelledAndAHaltedReviewPairAndTheirWorkspaceFolders (internal/beamcli/dobbyleftover_integration_test.go) to seed the review's batten run with shedrun.WriteSeed and a running status at Run-Shed, as production holds it, and assert its run directory is gone after the teardown. Unverified: whether origin's records branch keeps the child's blocked status after the local removal, and whether a commit of the record's removal needs a records push the way the cancelled case spawns one. (b) Accept the gap: leave the record and the logged Warning as they are, and the run's parent rules that the operator clears the run by hand."
  - id: F4
    carries: F4
    severity: LOW
    class: consistency
    location: pattern/PATTERN-pair-remote.md:155
    summary: "The settle bullet the diff edited says a review pair's entry is marked done and that neither settlement happens while batten's run is running, but a halted review's batten run reads running and settleClaim marks a Landed request's entry done before it reads batten's state"
    fix: "In pattern/PATTERN-pair-remote.md, in the bullet that opens `After a successful removal the composite settles the pair's board entry:`, scope the clause `neither happens while batten's run for the slug is running` to the settlement read from batten's state, and state that a request marked landed, which a halted review's teardown sets, marks the entry done whatever batten's state reads, as settleClaim in internal/pairteardown/claim.go does."
  - id: F5
    carries: F5
    severity: LOW
    class: decision
    location: internal/dobbyengine/passes.go#RunView
    summary: The Goal asks for a subject-gone fact on the run view that gates leftoverKind, but the diff carries only that the run is a review and reads reviewtask.TaskStands inside the teardown; no added entry to the decision record records the departure
    fix: "Two choices for the run's parent. (a) Accept the departure, as the arbiter's ruling already does: \"Keep the diff's form. Gating leftoverKind on a halted review and reading reviewtask.TaskStands in the teardown, at the leftover backoff, meets the Goal's subject-gone behaviour; no run-view fact is built.\" Under that ruling nothing in the target changes. (b) Build the Goal's form: read reviewtask.TaskStands when the run view is built, paced by the leftover backoff, and gate leftoverKind on that fact instead of on Review."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
    answer: The leftover-teardown bullet of pattern/PATTERN-pair-remote.md now lists the halted review run's pair, removed locally once neither its reviewed branch nor its pull request stands.
  - id: F3
    status: resolved
    answer: "tearDownLeftover now leaves Verdict empty and sets RefuseWhenBusy for a halted review. driverChecksSkipped then returns false for an entry not done and not landed, so waitQuiet runs; with QuietWait zero it probes once and refuses a busy driver with ErrDriverBusy. A resume whose driver already holds a lock or a live strand when the teardown starts is refused, not ended. A driver that starts after that one probe and before endOwnedBeforeSession is still ended, the same window every RefuseWhenBusy caller has."
  - id: F4
    status: open
  - id: F5
    status: open
    answer: "Held by the parent, and no added entry is listed, so it stays open and is carried. The arbiter's ruling bears on it, and the code bears its premise out: leftoverKind gates on runfsm.Halted and Review, and haltedReviewPairStays reads reviewtask.TaskStands only when the leftover wait runs out."
---

### [MEDIUM] A torn-down halted review's batten run stays live and wedged

**Location:** `internal/beamcli/dobbydeps.go#tearDownLeftover`

**Issue:** The round-1 fix keeps the `pairteardown.Result` and logs its `Warning`, which is the reachable half of F1.
The record itself still stands, and the code shows the consequence is wider than a stale entry in a list.

While a review's inner run is halted, batten's own record stays `running` at `Run-Shed`:
`haltedStep` in `internal/battenshed/innerrun.go` only reports state and returns, and the `HaltedReviewWithItsEntryEnded` row of `TestLeftoverKind` pins that batten state.
The halted-review request sets `Landed`, so `settleClaim` (`internal/pairteardown/claim.go`) returns `claimDone` before it reads batten's state, and the board entry becomes done.
After the removal:

- `clearDoneRuns` (`internal/dobbyengine/donerun.go`) takes only a run whose batten state reads done, so the run is never cleared, unlike a landed review, whose batten record reads done.
- `leftoverKind` returns nothing, since the pair is absent.
- Batten's state still reads running, and `runfsm.Act` answers act for `Halted` (child read from origin's records) or `Running` (no child found).
  `planPass` (`internal/dobbyengine/passes.go`) therefore keeps planning probe-tick passes.
  Each `lym batten run` meets `resumeRefusal` (`internal/battencli/resumereconcile.go`), which refuses an entry origin ended.
  The failing-pass count then posts the failing-pass notice to the orch.
- The step the logged warning names, `lym batten cancel <slug> --remove` (from `BattenFollowUp`), is itself refused by the `EntryEnded` / `done` branch in `internal/battencli/cancel.go` while the records are present.

The integration test seeds no batten record for the review pair, so it never reaches this state.
The Goal asks for the pair to go "as a landed review is", and a landed review's run leaves the dobby cleanly.

### [LOW] The pattern's settle rule contradicts the halted review it now names

**Location:** `pattern/PATTERN-pair-remote.md:155`

**Issue:** The diff adds "or a review pair's whose subject is gone" to the sentence ending "neither happens while batten's run for the slug is `running`".
For the halted review, batten's run reads `running` and the entry is marked done all the same, because `settleClaim` returns `claimDone` for a landed request before it reads batten's state.
The Go docs F4 named now read correctly (`Request.Landed`, `removalOf`, the Board claim paragraph of `internal/pairteardown/doc.go`), but this pattern sentence, in a hunk the diff changed, now states something false for the case it names.

### [LOW] The run view carries a review flag, not the subject-gone fact the Goal names

**Location:** `internal/dobbyengine/passes.go#RunView`

**Issue:** The Goal asks for a run-view fact that a review's subject is gone, gating `leftoverKind`.
The diff gates on `Review` and reads `reviewtask.TaskStands` in the teardown instead.
The arbiter's ruling accepts this form, and the code matches the ruling's premise.
The parent holds the finding, and no added entry settles it, so it stays open for the parent.

## Notes

- Focus item 1: settled above (F1).
  The run does not leave the dobby's run list the way a landed review's does.
- Focus item 2: settled in F3's answer.
  A resume already live when the teardown probes is refused; one that starts between the single quiet probe and the owned-process end is still ended.
- Focus item 3: `PATTERN-pair-remote.md`'s leftover bullet and `internal/dobbyengine/doc.go` list the halted review.
  `Request.Landed`'s doc matches its three setters: batten's Worktree-Teardown `teardownRequest`, and the dobby's landed and halted-review leftovers.
  The one remaining mismatch is F4.
- I ran no gate: the verify gate already covers build and test results, and the findings above rest on code reading.
