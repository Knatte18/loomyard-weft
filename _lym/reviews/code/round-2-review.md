---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "Neither choice landed: catchUpRun still discards report.Detached, and neither the reportDetached doc comment nor doc.go's catch-up bullet says a pass's own catch-up reports nothing. Ruled in scope, so carried as design."
  - id: F2
    status: resolved
    answer: "CatchUp's switch now has case run.OwnedElsewhere && run.Detached before case run.OwnedElsewhere, listing the slug in Detached only with no HandOver call, and TestCatchUp's row ARunOwnedElsewhereWithADetachedCodeWorktreeIsReportedAndNotHandedOver pins it."
  - id: F3
    status: resolved
    answer: "readRunForCatchUp calls the new fabricengine.ReadHeadDetached, which reads only headRef and ReadDetachMarker and runs no status."
findings:
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: internal/battencli/catchup.go#catchUpRun
    summary: "A run detached by hand while the dobby runs and owes no catch-up is met only by its own pass's scoped catch-up. That catch-up succeeds, and catchUpRun drops report.Detached, so the pass goes on and no notice goes out. The board entry asks for the detached run to be reported once."
    fix: "In internal/battencli/catchup.go#catchUpRun, after the HandedOver check, when slices.Contains(report.Detached, c.slug), post one notice to the run's parent and return nil, so the pass still goes on and is never refused. Use the parent-notice channel the readopt seam already uses (the Notice func wired at internal/battencli/readopt.go:92, posting to the run's parent), passed to battenCLI as a new seam field next to catchUp and filled in wire.go where c.catchUp is set. Word the notice as dobbyengine's reportDetached does: the code worktree has a detached HEAD, the push or hand-over waits, and the way forward is to check the task branch out again. Post at most once per detach: write a marker file under shedrun.ScratchDir(location, slug) when the notice goes out, skip the post while it stands, and remove it on a catch-up that no longer lists the slug as Detached. Unverified: that the readopt Notice func can be called from a pass at this point (it is built in readopt.go for the readopt stop); if it cannot, build the same creel post to the nearest live orch above the run that wire.go:1196's Notify seam makes. Add one row to an existing battencli catch-up test that drives catchUpRun with a fake catchUp reporting Detached [slug] twice and asserts one posted notice and a nil error both times."
---

### [MEDIUM] A pass's own catch-up drops a detached run's report

**Location:** `internal/battencli/catchup.go#catchUpRun`

**Issue:** This is the carried F1.
The parent ruled it in scope, so it carries as fixer work.
`catchUpRun` (`internal/battencli/catchup.go:50`) reads only `report.HandedOver`.
With F2 in place, the pass's scoped catch-up (`wire.go:950`) succeeds for a detached run, whether owned here or elsewhere.
Two paths follow.
An owned-here run's pass goes on with no word of the detach.
An owned-elsewhere run's pass goes on to `refuseByAct`, which refuses it as owned elsewhere and points at `lym adopt` (`arm.go:738`), with nothing said about the detached worktree.
The dobby's `reportDetached` (`catchupwait.go:82`) runs only on the dobby's own owed catch-up or a beam hand-over.
A detach made while the dobby owes no catch-up is therefore never reported.
That was the incident's shape: the run was detached mid-run.
The fixer report gives F1 no disposition.
The docs do not take choice (a) either: `doc.go`'s bullet says only "The dobby posts one notice for each run a successful catch-up lists as Detached".

## Focus trace

- **Focus 1, pass catch-up and dobby catch-up.**
  The dobby's owed catch-up reports a detached run once per detach.
  `reportDetached` replaces `catchUpDetached` with each successful catch-up's list, so a run is noticed again only after a catch-up stops listing it.
  `TestRun_CatchUp`'s new case pins that, together with the fact that the run's pass is still scheduled.
  The pass's scoped catch-up reports nothing, which is F1.
  `doc.go` states the dobby's behaviour as the code has it, but it does not say that the pass's catch-up stays silent.
- **Focus 2, a run owned elsewhere whose pair is detached.**
  `CatchUp` lists the run in `Detached` only and calls no `HandOver`, so `HandOverOwnedElsewhere`'s pair push (`pairteardown/handover.go:313`) is not reached, and the catch-up succeeds.
  A beam dobby's `handOver` reports the run, stays up and retries at each probe tick, so the hand-over happens once the branch is back (`TestRun_ForeignOwner`'s new row).
  A prime or hub dobby does not owe the catch-up again.
  `oweHandOverCatchUp` keeps `handedOver[slug]` while the run still answers hand over.
  The hand-over then waits for `lym batten run <slug>` or a dobby restart, as the notice and `doc.go` say.
- **Focus 3, the detach read.**
  `ReadHeadDetached` reads the head through `snapshotReader.headRef`, which reads the HEAD file for files ref storage.
  It runs git only through `HeadBranchThroughGit` for other ref storage, plus whatever `filesRefStorage` reads.
  It then reads the marker file.
  It runs no status.
  Any error from either read, or a marker read other than not-exist, fails `ReadRun` and with it the whole catch-up, as other `ReadRun` errors already do.
  The head and marker cases are combined correctly as `detached && !marker`.
  `HasUnpushed` folds the git failure of `@{u}..HEAD` on a detached HEAD into true, so a hand-detached pair always reads `Ahead` and is always listed.
  A marked detach reads as before and goes to `PushOwed`.

## Observations outside this round's rules

This round is incremental, so it raises new findings only at BLOCKING and only on a changed hunk.
The following do not meet that bar and are recorded here only:

- `_lym/landing/summary.md` says `readRunForCatchUp` reads `Detached` through `fabricengine.ReadDetachState`, but since F3 it calls `ReadHeadDetached`.
  The summary also leaves out the owned-elsewhere case, the beam dobby's waiting hand-over and their tests.
- Its blast radius of `dobby` does not name the `lym batten run` pass catch-up or the agent instruction changes, which the diff also touches.
