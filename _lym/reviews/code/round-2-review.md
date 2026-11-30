---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: startOver now calls SetAheadOf(nil) before removeRecord, so a failed clear returns an error with the verdict record kept; the new TestAheadCheck_Call row fails the seam once, asserts the verdict is kept, then asserts the next Call clears the mark and leaves no record.
  - id: F2
    status: resolved
    answer: PastPlanApproval walks both on_done and on_stuck from the plan Bouncer's on_done and never on_reroute. In jacquard-recipe.yaml that reaches the Code-Bouncer ring, while the Plan ring is reachable only from Plan-Bouncer's own on_stuck and stays off. TestPastPlanApproval pins Code-Burler-Review and Code-Burler-Fix true, and Plan-Burler-Review and Plan-Burler-Fix false.
  - id: F3
    status: resolved
    answer: TestNewAheadVerdictGate covers the missing, invalid and valid verdict files over snapshot directories a and b.
  - id: F4
    status: resolved
    answer: TestAheadOfFollowsItsSlugs covers Rename, RemoveTask, Prune and MakeSketch carrying or clearing ahead_of.
  - id: F5
    status: resolved
    answer: aheadDependencies passes board.RecipeOf, which falls back to board.default_recipe (internal/boardengine/config.go recipeOf), and the tier1 test's bare entry at Finalize reads Planned false under darn.
  - id: F6
    status: resolved
    answer: writeSnapshot returns the parse error, and awaitApproval records "snapshot plan does not parse" with the error past the wait; a TestAheadCheck_Call row pins the yield and the reason.
  - id: F7
    status: resolved
    answer: pairRecordsTip wraps a pairTaskBranchLocal failure in ErrRecordsTipUnreadable. A not-found branch falls back to names[0], whose absent records branch fails RefSHA, which is wrapped too.
  - id: F8
    status: resolved
    answer: The subtest pushes a commit to origin's bare repository with gitkit.CommitOnBare and asserts the snapshot fetches that tip with FromOrigin true and writes no local branch.
  - id: F9
    status: resolved
    answer: The fixer's inline clear is sound, since a mark left standing would make the later Plan-Write assertion pass whatever the status; the row asserts Planned false while the dependency carries ahead_of.
  - id: F10
    status: resolved
    answer: The mark subtest asserts the board HEAD subject "board ahead_of of" the caller, and that an unchanged list leaves HEAD in place.
  - id: F11
    status: resolved
    answer: agentconfig gains RoleAheadCheck in its role list, template.yaml gives it [scribe:prose], and the seat sets ConfigRole. TestLoad_TemplateListsEveryRole iterates agentconfig.Roles(), so it covers the new role. Skills resolves per role, not per engine.
  - id: F12
    status: resolved
    answer: summary.md's Merge danger now reads "**Blast radius:** hub".
  - id: F13
    status: resolved
    answer: EndRaddleEntry and ClearProjectRunStatus both call clearEndedRunFacts after setting the status.
---

This is an incremental round over the fixes listed in `_lym/reviews/code/round-2-changes.md`.
Every prior finding is resolved, and no changed hunk holds a new BLOCKING defect.

## Focus directives, each judged

- **startOver and writeVerdict when SetAheadOf fails.**
  Not a defect.
  A failed clear in `startOver` returns before `removeRecord`, so the verdict record stands and the next Call retries the clear, including when every dependency has landed by then: `startOver` runs before the landed check.
  A failed set in `writeVerdict` leaves the verdict record written with no mark.
  The next Call's `startOver` sees the verdict, clears the mark, which is a no-op change on the store, and starts over with fresh snapshots.
  That re-runs the check session, which D2's start-over bound allows.
- **PastPlanApproval over the shipped recipes.**
  Not a defect.
  In `contracts/recipes/jacquard-recipe.yaml`, Plan-Bouncer carries `approve_seam: plan` and its `on_done` is Drift-Await.
  The walk reaches Drift-Await through Friction-Reflect, the Code-Bouncer ring included through Code-Bouncer's `on_stuck`.
  The Plan ring is reached only from Plan-Bouncer's own `on_stuck` and Webster's `on_reroute`, neither of which is walked.
  So a dependency sent back to Plan-Write or into the Plan-Review ring no longer counts as planned, which matches D2's case of a dependency sent back past approval.
- **The recipe that judges a dependency with no recipe field.**
  Not a defect.
  `board.RecipeOf` returns the entry's recipe or `Outputs.DefaultRecipe`, the board's `default_recipe`, which is the recipe the board runs the entry under.
- **A snapshot plan that fails to parse, and a standing pair whose task branch cannot be read.**
  Not a defect.
  An unparsable plan yields and, past the wait, gives `wait` with the parse error as the reason.
  A standing pair whose task-branch read fails, or whose branch is not found, ends in an error wrapping `ErrRecordsTipUnreadable`, which `aheadSnapshot` maps to `ErrAheadSnapshotUnreadable` and the producer reports as Stuck with D2's way forward.
- **The check session's seat role.**
  Not a defect; see F11's answer.
- **The tests the focus lists.**
  Each named case is driven: the verdict gate's three cases, the rename, remove, prune and Sketch rows, a dependency carrying its own `ahead_of`, `SetAheadOf`'s commit and no-change return over git, and the fetch by SHA of an origin-only tip.

## Rejected

- `Board.SetAheadOf` pushes synchronously, like a landing's done mark, where D9 says "like a status transition", whose push is the background pusher.
  The setter is unchanged this round, and an incremental round raises only BLOCKING findings on changed hunks, so it is not raised.
- The Reinvoke interrupt policy re-takes the snapshots, removing the snapshot directory first, before the session producer reattaches to a live check session.
  A live session can see its snapshot files replaced mid-read.
  This is unchanged code below the incremental bar.
