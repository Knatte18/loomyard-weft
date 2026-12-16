---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/battencli/readopt.go:82
    summary: "Re-making a gone review pair passes no OriginBranch, so it can adopt the author's own branches from origin with no review mark and then push to them"
    fix: "In hubReadoptSeams' Add, read reviewedBranch(location, slug) and pass it as AddOptions.OriginBranch beside AdoptLocal and AdoptOnly. In internal/fabricengine/add.go readBranches, let a set OriginBranch win over the AdoptOnly lookup through PairTaskBranchOrOrigin, so codeBranch is the reviewed branch and the records probe takes the short-circuit that never reads the author's records. A pair whose local records branch is gone is then refused as ErrNotLive instead of adopting the author's, and one that still has it keeps or regains the mark, since addOriginRecord ors in FromOrigin. Add one flow to the fabricengine test TestAdd_WiresAPairAndRollsBackAFailedOne: an adopt-only add over a named branch with no local records, where origin holds the author's records, is refused with nothing made. Unverified: how fabriccore.JudgeWarpLeftover answers a local review branch that is ahead of origin under fromOrigin with a live records branch, and the way forward failReadopt words for ErrNotLive on a review; read both before the edit."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/pairteardown/removal.go#IsReview
    summary: "Once a finished review's pair and board entry are both gone, IsReview reads false and the dobby's done-run clear archives and deletes the author's branch on origin"
    fix: "Make the run's own records say it is a review. In internal/shedrun, beside WriteChildRecipe and ReadChildRecipe, add a writer and a reader of a small review record in batten's run directory on the prime. Write it in CreateWorktree in internal/battencli/wire.go once reviewedBranch returned a branch and before top.Add. In pairteardown.IsReview read it as a third source, after the pair's origin record and the board entry. discardTaskBranchIfPresent, hubCancelDeps and PairStands then answer right while the run directory stands, and ClearDoneRun calls the discard before it removes that directory. Extend TestReviewTask_PairStandsWhileOriginHoldsTheBranch, or the existing test of ClearDoneRun, with a done review whose pair and board entry are gone while origin holds the branch, and compare origin's refs. Add the record to the PATTERN-run-records background if that file lists run records. Unverified: that the status commit carries a new file of the run directory as it carries the child-recipe record."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/battencli/review_integration_test.go:30
    summary: "The new review flow test hand-writes board.json, another module's record, which PATTERN-test-stand-ins forbids"
    fix: "Replace the writeHubBoard call with the board's own writer, as TestFile in internal/reviewtask does: boardengine.OpenHub(h.Path), then UpsertTask with slug login, title, kind task, labels, recipe sampler and origin_branch login, then SetStatus(slug, &status) with status from boardengine.RunStatus(\"running\", \"Run-Shed\"). Leave the older callers of writeHubBoard alone. Unverified: that SetStatus admits a run status straight from draft."
  - id: F4
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/reviewtask/head_test.go#TestHeadOf
    summary: "TestHeadOf writes GitHub's answers by hand, now with a title and a body, where PATTERN-test-stand-ins asks for recordings of the real service"
    fix: "Build each row's github.PullRequest by unmarshalling a recorded answer kept under internal/reviewtask/testdata, with a note beside it naming the command, the date and the API version. Pull request 6 of Knatte18/lym-test, the one head_realgithub_test.go names, gives the open row through `gh api repos/Knatte18/lym-test/pulls/6`. Record the fork, merged and closed rows from real pull requests of such kinds, and cut the recordings to the fields headOf reads. Unverified: which pull requests offer those states and whether a merged one with its repository gone can be recorded; drop a row no recording covers and say so in a Loosened-Check trailer."
  - id: F5
    severity: BLOCKING
    class: consistency
    origin: handler
    location: internal/reviewtask/file.go:21
    summary: "taskLabel repeats the literal research that boardengine.LabelResearch already declares, against PATTERN-code-conventions' one named constant"
    fix: "Delete the taskLabel constant and its comment, and use boardengine.LabelResearch in taskFields; file.go already imports boardengine and the constant is exported from internal/boardengine/labels.go."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/pushanchored.go:237
    summary: "A review pair whose origin record is not written yet reads as ordinary, so a push started during the add or after a killed add sends its records under the author's branch name"
    fix: "In PushPairAnchored move the IsReviewPair read to after acquireTeardownShared succeeded, since Add holds that lock exclusively until the record is written. For an add killed before the record, guard the starters that know the board: in startRunPushers in internal/battencli/teardownpush.go return before the pair's restartPusher when pairteardown.IsReview(location, slug) is true, and warn and start none when it fails. Do the same where dobbyRunViews starts a run's pusher through runActs.startPusher in internal/battencli/dobbyreads.go. Unverified: the exact line of that second start, which was not read."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/cleanup.go#readUnderLock
    summary: "`lym fabric cleanup --apply --remote` archives and deletes the author's records branch on origin when a review's local records branch is left with no worktree"
    fix: "Before the sweep takes an orphan, read the origin record at the tip of the local records branch and treat a branch whose record carries Review as local only: archive nothing on origin and drop the remote job, keeping a local set-aside tag. Carry the answer as a field of fabriccore's CleanupOrphanFacts, so the rule decides and a tier0 row pins it. Until that holds, the sentence in pattern/PATTERN-pair-remote.md that no verb archives or deletes a branch on origin for a review pair is false. Unverified: which existing reader returns an anchored file of a records branch for fabricengine's own use; RecordsBranchFile is the exported one battencli calls."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/fabricengine/ownerarchive.go#ArchiveOwnerTips
    summary: "The owner archive of `lym beam start` and of a hand-over pushes a review pair's commits to origin as archive-owner tags, against the new rule that nothing of it goes to origin"
    fix: "In ArchiveOwnerTips skip a pair for which IsReviewPair(hubPath, pair.Pair.WorktreeName) is true; the prime's entry reads false, since it has no origin record. In fabricengine's hand-over read, leave the pair's two archive actions out for a review pair through a fact HandOverRule reads. HandOver removes the pair with Force and no Snapshot because the archive held its uncommitted files, so in removalOf in internal/pairteardown/removal.go also set Snapshot for a review when req.Force is set. Add a review pair to the existing owner-archive test and compare origin's refs."
  - id: F9
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/samplerengine/config.go:49
    summary: "sampler.land is open to the hub file, profiles and any task's settings, so an ordinary sampler task with it off ends done and is torn down as landed though its work never reached the parent"
    fix: "Let lym alone decide the gate. Where internal/loomcli/wiring.go builds settingLookup, wrap it to answer module sampler, key land with the negation of fabricengine.IsReviewPair(location.HubPath, location.WorktreeName), as rowSettings in internal/battencli/window.go already overrides batten.open_window. Keep the key known for configreg.CheckSettingKey, and say in template.yaml, samplerengine's doc.go and the recipe comment that lym sets it and a written value is not read. Then seededSettings has no use: drop it, its wire.go call and TestSeededSettings, and pin the lookup in the existing sampler wiring test. Unverified: the line that builds settingLookup, and that every row's gate reads this lookup."
  - id: F10
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/battencli/teardownpush.go:88
    summary: "Worktree-Teardown's Level now asks origin and GitHub while it holds the hub's prime lock, and a failed read halts the finished run"
    fix: "Make Level answer (false, nil) for a review pair without any network read, by replacing the reviewtask.TaskStands call with fabricengine.IsReviewPair(location.HubPath, slug). The row then ends Done with the pair standing, and the dobby's landedPairStays, which holds no prime lock and retries, keeps or removes it. Update the teardownPushSeams comment, and change TestReviewTask_PairStandsWhileOriginHoldsTheBranch to expect the pair to stand after both teardown calls. TestRemovalsOfAReviewPair holds the local removal and the Stands table holds the decision. Unverified: that the changed assertion still fails when Level is broken."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reviewtask/file.go#File
    summary: "`lym review --profile <unknown>` files and releases the task, makes its pair and only then stops at Seed-Child, though File says every refusal comes before the first write"
    fix: "Add a Profiles seam to Deps returning runprofile.Profiles, filled in HubDeps with runprofile.Load(configengine.Dirs{Board: fabriclayout.BoltDir(prime.HubPath)}), the call internal/orchcli/rolerequests.go makes. In File, when req.Profile is set, return the error of Profiles.Lookup before any write; it already names the known profiles and the way forward. In TestFile file the first row under light, which the shipped template holds, and add a refusal row for an unknown profile."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/view.go:228
    summary: "The waiting view shows a ready review as held by the run caps it starts past, and takes a slot off the count for it"
    fix: "In BuildView treat task.Review like the open front task in the cap branch: leave AtMaxRuns, AtHubMaxRuns and HubUnread false, decrement neither slots nor hubSlots, and keep the AtPlanAheadMax test. Add one row to the waiting table in view_test.go with the caps full, a review and an ordinary task, expecting only the ordinary one capped."
  - id: F13
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/pairteardown/leftover.go#RemoveOrphanPair
    summary: "A review pair the old verb made carries no mark, so after the upgrade the dobby removes it as an ordinary orphan while its pull request is open, pushing its records branch under the author's name"
    fix: "Two choices. Accept the manual step in the change description's Merge danger section, and correct it there: besides archiving the tips, the ordinary removal pushes the records branch under the author's name, which the deleted prreview doc gave as the reason for a local removal. Or have IsReview also answer true for a slug the old record .lym/review-pair/pairs.json names, until no such pair stands, against the repository's rule of no compatibility shims."
  - id: F14
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/dobbyengine/leftover.go#leftoverKind
    summary: "A review halted or stopped at any row keeps its pair after the branch and the pull request are gone, though the entry says the dobby tears it down once neither holds"
    fix: "Two choices. Accept the gap the change description names, that a halted review's pair stays until the run is resumed or cancelled, and have the parent rule on it. Or build it: give the run view a fact that a review's subject is gone, read through reviewtask.TaskStands at the leftover teardown's backoff, and let leftoverKind return a kind for a halted review with it, torn down locally as a landed review is."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/starts.go#runsInFlight
    summary: "A review's first pass counts as a slot on every later tick until its run is listed, so it can hold the queue for that window"
    fix: "Add a review field to the flight struct in internal/dobbyengine/passes.go, set it from task.Review in startFirstPass, and skip such a flight in runsInFlight's count of unlisted first passes."
  - id: F16
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/originreconcile.go:330
    summary: "One pair with an origin record and no .weft lock directory now fails the whole hub-scope origin reconcile, since the mark is read for every pair"
    fix: "In originTargets, on an IsReviewPair error under a hub scope log a Warn naming the pair and continue, so that pair's branches are not judged, as an unreadable detach marker is already handled above it. Under a run scope keep returning the error."
  - id: F17
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reviewtask/file.go:74
    summary: "A branch whose whole name is digits can never be reviewed, since the target is always read as a pull request number"
    fix: "In File, when req.Target opens with refs/heads/, cut the prefix and take the rest as a branch name without the Atoi. Name that form in the verb's Long help beside the sentence on numbers."
  - id: F18
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/reviewpair.go:64
    summary: "FetchDefaultBranch refuses a rewound default branch, so the perch diffs against a stale base with only a Warn"
    fix: "Open the refspec with +, as fetchMovedHeads does for the same kind of tracking ref."
  - id: F19
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomshed/samplersession.go#subjectGone
    summary: "The subject read runs inside the wake and its git half takes no context, so an unreachable origin holds back the done flag and a pause for as long as the call waits"
    fix: "Run deps.SubjectGone in one goroutine at a time that delivers to a buffered channel on samplerRun, and have each wake read that channel without blocking. Start the next read only once the last one delivered and samplerSubjectInterval has passed. TestSamplerSession_SubjectGone then needs a synchronised fake, since its reads would run on another goroutine."
  - id: F20
    severity: LOW
    class: design
    origin: lens:code-affected-set
    location: internal/pairteardown/runread.go:159
    summary: "A review cancelled with its pair kept reads as no run, since the read asks origin for the slug's own branch, so the dobby's kept-pair notice leaves the pair out"
    fix: "In hubRunReader's taskBranchOnOrigin return true when fabricengine.IsReviewPair(prime.HubPath, slug) is true: a standing review pair is then no crash leftover, and a removed one still reads as one through the existing call."
  - id: F21
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabricengine/snapshotpushowed.go#RunCommitsAhead
    summary: "RunCommitsAhead reads every review pair as owing a push, so a tender resume lists a push for it that never starts"
    fix: "For a worktree that is not the prime, return false when IsReviewPair(l.HubPath, l.WorktreeName) is true, as TipsOnOrigin already answers held, and say so in the doc comment."
  - id: F22
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/cancelcmd.go:66
    summary: "Texts beside the changed behaviour are stale: the cancel and fabric remove help, the NoSlot field comment, the sampler config's glossary row and the orphan notice"
    fix: "Four edits. In the cancel help say that a review's removal is local and leaves origin's branches, and say the same of --remote in the remove help in internal/fabriccli/fabric.go. In internal/dobbyengine/passes.go add a review to the NoSlot field comment. In docs/reference/weaving-glossary.md:114 add sampler.land to the sampler row. In postOrphanNotice in internal/dobbyengine/orphan.go replace the clause that the branches are kept under archive tags with one true for both removals, that its commits are kept under tags."
  - id: F23
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description claims more than the diff holds: that no cancel or cleanup touches origin's branches for a review, that the tests had not been run, and a blast radius of fabric alone"
    fix: "Once F2 and F7 are fixed keep the sentence on cancel and cleanup; otherwise limit it to what holds. Replace the Testing paragraph's last line with the state of the tests when the fix round ends. Set the Blast radius line to the one word runs, since the diff also changes dobby starts, the sampler recipe, the board format and pair teardown."
---

### [BLOCKING] A re-made review pair can become an ordinary pair over the author's branch

**Location:** `internal/battencli/readopt.go:82`

**Issue:** `hubReadoptSeams`' `Add` passes `AdoptLocal` and `AdoptOnly` and never the reviewed branch.
`readBranches` then names the pair through `PairTaskBranchOrOrigin`.
With nothing local, that finds origin's `login`, or `hanf/login` for slug `login` when origin also holds its records branch.
The default slug is the branch's last segment, so this is the ordinary naming.
`FromOrigin` is false, so `addOriginRecord` keeps the adopted record's `Review` false, and `readoptGonePair` spawns a push at once.
It happens where the run resumes with no local trace of the pair, such as after another machine adopts it, and the author uses the same tooling.
The change description says a review cannot be adopted by another machine, but I found no code that refuses it.
Where the local records branch still stands, the same call compares it with the author's unrelated records, and a divergence refuses the resume.
Two lenses found this from both ends.

### [BLOCKING] A finished review's author branch can be deleted on origin

**Location:** `internal/pairteardown/removal.go#IsReview`

**Issue:** `IsReview` reads the pair's origin record and then the board entry, and answers false when both are gone.
The verb's help tells the operator to run `lym fabric remove <slug>` once the review is done, while origin still holds the branch.
Batten's state is done by then, so `settleClaim` marks the entry done, and the next `Land` of any run, or a hand removal, takes it off the board.
If that comes before the dobby's done-run clear, `discardTaskBranchIfPresent` finds the author's branch by the slug.
`DiscardTaskBranch` then archives it and deletes it on origin.
`lym batten cancel <slug> --remove` reaches the same discard.
The order of events is narrow, but the loss is another author's branch.

### [BLOCKING] The review flow test hand-writes the board's record

**Location:** `internal/battencli/review_integration_test.go:30`

**Issue:** The test writes `board.json` as a literal.
`PATTERN-test-stand-ins` says a test never hand-writes another module's state, and that a record of another module is written by that module's own writer.
The helper has older callers, but this call site is new in the diff, and the review fields it writes skip `checkReviewFields`.

### [BLOCKING] GitHub's answers are written by hand in the head test

**Location:** `internal/reviewtask/head_test.go#TestHeadOf`

**Issue:** The rows build `github.PullRequest` values by hand, and the diff adds a hand-written title and body.
The pattern covers GitHub and libraries of other repositories, and says what a stand-in answers is recorded, never written by hand.
The test moved here from `internal/prreview` with the same debt.

### [BLOCKING] The review label is a second constant for one name

**Location:** `internal/reviewtask/file.go:21`

**Issue:** `boardengine.LabelResearch` already names this label, and `PATTERN-code-conventions` asks for one named constant, declared once and referenced everywhere.
This is small, and blocking only because the constraint makes it so.

### [MEDIUM] A pair with no origin record yet is pushed like any other

**Location:** `internal/fabricengine/pushanchored.go:237`

**Issue:** The origin record is the last thing an add writes.
`PushPairAnchored` reads the mark before it takes the teardown lock the add holds, so a push started during the add keeps a stale answer.
An add killed before the record leaves a standing worktree with no mark, and the next resume starts its pusher.
The code branch is level with origin at that point, so the exposed side is the records branch, under the author's name.

### [MEDIUM] The fabric cleanup sweep reaches the author's records branch

**Location:** `internal/fabricengine/cleanup.go#readUnderLock`

**Issue:** The sweep judges records branches by name and never reads the review mark.
A branch still checked out in a registered records worktree is protected, so this needs both worktrees gone and the local branch left.
With `--apply --remote` the sweep then archives origin's tip of that name and deletes the branch under a lease on the tip it read itself.

### [MEDIUM] The owner archive pushes a review's commits to origin

**Location:** `internal/fabricengine/ownerarchive.go#ArchiveOwnerTips`

**Issue:** `archiveOwnerTips` in `internal/beamcli` passes every listed run's pair, and `HandOverRule` archives both sides of a pair.
Neither asks whether the pair is a review, so its local commits go out as `archive-owner/` tags.
The changed PATTERN text says nothing of a review pair goes to origin.
The author's branch itself is not touched.

### [MEDIUM] `sampler.land` can end an ordinary task unlanded and marked done

**Location:** `internal/samplerengine/config.go:49`

**Issue:** The entry needs only that a review lands nothing.
The key is open to every layer, so any sampler task can skip `Describe`, `PR-Review` and `Finalize`.
Its child is then done, `Land` sees no landed code, and `teardownRequest` still sends `Landed: true` and `Remote: true`.
The entry is marked done and the pair removed with its origin steps.
For a review, the seeding does win over the task's settings and its profile.
A later write to the pair's local config could still turn landing on, although the template says it is always off.

### [MEDIUM] The teardown row reads the network under the prime lock

**Location:** `internal/battencli/teardownpush.go:88`

**Issue:** `worktreeTeardownProducer.Call` runs `Level` inside `underPrimeLock`, and its doc says the row waits on no network.
`Level` now lists origin's branch and may read GitHub.
`PATTERN-pair-remote` says a git call to an unreachable host waits machine-wide, from two to thirty minutes, so the hub's prime lock can be held that long.
A failed read makes the row Stuck, so a short outage halts a review that is already finished, where the dobby would have retried.

### [MEDIUM] An unknown profile is found only after the pair is made

**Location:** `internal/reviewtask/file.go#File`

**Issue:** `lym board upsert` looks the profile up in `prepareEntrySettings`, which `File` bypasses.
The task is filed and released, and its run stops at Seed-Child on `ErrInvalidRunSettings`.
`TestFile` files under `careful`, a profile the shipped template does not hold, so the test pins the gap.

### [MEDIUM] The overview says a review waits for a slot

**Location:** `internal/dobbyengine/view.go:228`

**Issue:** `BuildView` never reads `task.Review`.
With the caps full, a released review shows as held by them, although the dobby starts it past both.
Each waiting review also takes a slot off the view's count, so a later task can show as capped when it is not.

### [MEDIUM] Review pairs from the old verb lose their protection on upgrade

**Location:** `internal/pairteardown/leftover.go#RemoveOrphanPair`

**Issue:** Such a pair has no mark and no board entry, and its record is no longer read.
Once idle past the grace it is removed as an ordinary orphan, whatever its pull request's state.
The change description tells the operator to remove these pairs first, with a verb the upgrade deletes, and leaves out that the removal pushes the records branch.

### [MEDIUM] A halted review outlives its branch

**Location:** `internal/dobbyengine/leftover.go#leftoverKind`

**Issue:** The entry says the dobby tears the pair down once neither the branch nor the pull request holds.
The diff does so for a finished run, and ends a live session whose branch is gone.
A run halted at any row, such as after its session died, is neither, so its pair stays until someone resumes or cancels it.
The change description states this, but no decision in the record grants it.

### [LOW] A review's first pass takes a slot until its run is listed

**Location:** `internal/dobbyengine/starts.go#runsInFlight`

**Issue:** `startReady` leaves the count alone for a review, but the next tick counts every unlisted first-pass flight.
The changed doc says a review takes no slot.

### [LOW] One damaged pair fails the hub reconcile

**Location:** `internal/fabricengine/originreconcile.go:330`

**Issue:** `ReadOriginFor` returns an error for a record whose lock directory is missing, and `originTargets` now calls it for every pair and returns that error.
Before, only a run-scope reconcile read such a record here, for its own pair.

### [LOW] An all-digit branch name cannot be named

**Location:** `internal/reviewtask/file.go:74`

**Issue:** `strconv.Atoi` claims the name as a pull request number.
The refusal that follows offers no way to mean the branch.

### [LOW] A rewound default branch leaves the review base stale

**Location:** `internal/fabricengine/reviewpair.go:64`

**Issue:** The refspec is not forced, so git refuses the update.
The caller logs a Warn, and the perch then measures from the old tip.

### [LOW] A slow origin delays the end of the session

**Location:** `internal/loomshed/samplersession.go#subjectGone`

**Issue:** The read blocks the wake, and `CodeBranchOnOrigin` takes no context.
While it waits, the row sees neither `lym loom sampler-done` nor a pause.

### [LOW] A kept cancelled review disappears from the kept-pair notice

**Location:** `internal/pairteardown/runread.go:159`

**Issue:** `runfsm.Derive` drops a cancelled record whose task branch is not on origin, as the leftover of a crashed cancel.
For slug `login` over `hanf/login` that read is false while the pair stands.

### [LOW] A resume reports a push that never starts

**Location:** `internal/fabricengine/snapshotpushowed.go#RunCommitsAhead`

**Issue:** A review pair always holds commits origin lacks, and this read has no review check.
The lens traced the caller in `internal/tendercli/deps.go`; I did not read it myself.

### [LOW] Help, comment, glossary and notice texts are stale

**Location:** `internal/battencli/cancelcmd.go:66`

**Issue:** The cancel help says `--remove` archives and deletes the task branch on origin, which a review's cancel no longer does.
The `NoSlot` comment, the glossary's sampler row and the orphan notice likewise miss the new case.

### [LOW] The change description claims more than holds

**Location:** `_lym/landing/summary.md`

**Issue:** It says cancel and cleanup never archive or delete a branch on origin for a review, which F2 and F7 disprove.
It also says the tests had not been run, and names one module as the blast radius of a change that reaches the board, the dobby and the sampler recipe.

## Rejected

- An open front task holds a review back (`code-scope` F2): `PATTERN-dobby-runs` says no other task starts while one is open, so the hold is the repository's rule.
- A review's records are not pushed either (`code-scope` F3): the entry keeps the add over `OriginBranch`, which names the records branch after the author's, so pushing it would land on the author's name.
- A review holds no slot for its whole run (`code-scope` F4): it follows from starting at once and ahead of the queue, since a run that waits days on the operator would otherwise block that queue.
- The `Review` field and `IsReviewPair` as a seam tailored to one consumer, against fabric isolation: the mark states a fact about the pair's branches, and several modules read it.
- The perch's fixer committing in a review pair: its commits stay on the local branch, no push path carries them, and the entry lets a profile turn the perch on.
- Removed rows such as the refusal of an unrecorded pair: the functions they tested are gone, and the `Stands` table and `TestRemovalsOfAReviewPair` hold what remains.
