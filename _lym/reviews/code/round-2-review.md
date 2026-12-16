---
verdict: BLOCKING
findings:
  - id: F24
    severity: BLOCKING
    class: consistency
    location: internal/loomcli/samplerwiring.go:65
    summary: The sampler.land key name is a repeated literal "land" in samplerSettingLookup and in samplerengine's Categories map, against PATTERN-code-conventions' one named constant, and a rename that misses the loomcli copy would let a review's Finalize land the author's branch
    fix: "In internal/samplerengine/config.go declare one exported constant beside configModule, with a doc comment, such as `// LandKey is the sampler config key that says whether a run describes and lands its change.` and `const LandKey = \"land\"`. Use it as the key of the Categories entry in ConfigSpec in place of the literal \"land\" (the struct tag `yaml:\"land\"` stays, since a tag cannot take a constant). In internal/loomcli/samplerwiring.go samplerSettingLookup replace `key == \"land\"` with `key == samplerengine.LandKey`; samplerwiring.go already imports samplerengine."
  - id: F25
    severity: BLOCKING
    class: consistency
    location: internal/reviewtask/head_test.go#TestStanding_Stands
    summary: TestStanding_Stands hand-writes the answers of Standing.OnOrigin, a seam fabricengine.CodeBranchOnOrigin fills in production, including a made-up error, so it stands in for a repository module, which PATTERN-test-stand-ins forbids
    fix: "Delete TestStanding_Stands from head_test.go and drive Standing.Stands through the real origin read in internal/reviewtask/file_integration_test.go, which already builds a hubforge hub at tier1. In a new subtest or a second table in TestFile, build `standing := reviewtask.HubStanding(h.Location)` and replace only `standing.Heads` with a scriptedHeads of states (1 open, 2 closed, 3 merged); scriptedHeads answers values of reviewtask's own Head type for a seam reviewtask's own githubHeads fills, so it may stay. Rows over h's origin, which TestFile already gives the branches hanf/login and feature/no-pull-request: (hanf/login, 2) stands; (feature/absent, 0) does not; (feature/absent, 1) stands; (feature/absent, 2) and (feature/absent, 3) do not; (feature/absent, 4) is an error, since scriptedHeads fails a number it lacks. For the unreadable-origin row, provoke the error in the real module through a second hubforge.CopyHub whose prime's origin URL is set with `gitkit.Git(t, prime, \"remote\", \"set-url\", \"origin\", <a path that does not exist>)` and assert Stands returns an error. Unverified: that fabricengine.CodeBranchOnOrigin (remoteHeadTip through ls-remote) returns an error, not false, for an origin path that does not exist; if it returns false, drop that row and name it in a Loosened-Check trailer with that reason. Unverified: that the moved rows still fail once Stands is broken."
  - id: F26
    severity: MEDIUM
    class: consistency
    carries: F13
    location: internal/pairteardown/leftover.go#RemoveOrphanPair
    summary: The change description's Merge danger entry (in _lym/landing/summary.md) says only that the dobby archives an old, unmarked review pair's tips on origin, and leaves out the push of its records branch under the author's records-branch name that the ruling asks it to state
    fix: "The arbiter's ruling on F13 reads: \"Keep the manual step and add no IsReview fallback on the old pairs.json, as the record's replacement decision and the no-shim rule require. The fixer corrects the Merge danger entry to state everything the ordinary orphan removal does on origin to a pair lym pr review made, the records-branch push under the author's name included, checked against the code.\" The code bears its premise out: for a pair with no review mark, RemoveOrphanPair calls fabricengine.ArchiveOwnerTips, which pushes owner archive tags of the code and records tips with the uncommitted files committed onto them, then td.Run with a request that is neither Local nor marked review, so removalOf leaves it an ordinary removal, whose archive step pushes the weft branch before its archive tag, as pattern/PATTERN-pair-remote.md states. Rewrite the second bullet of the Merge danger section of _lym/landing/summary.md to say: review pairs made by lym pr review carry no mark; remove each with lym pr remove <number> before this is installed; afterwards the dobby removes each as an ordinary orphan pair, which pushes owner archive tags of its code and records tips, its uncommitted files committed onto them, and pushes its records branch to origin under the author's records-branch name. Leave the Door and Blast radius lines as they are."
  - id: F27
    severity: LOW
    class: decision
    carries: F14
    location: internal/dobbyengine/leftover.go#leftoverKind
    summary: A review halted at any row keeps its pair after its branch and pull request are gone; the arbiter accepted the gap, but no added entry of the decision record settles this held finding
    fix: "Two choices for the run's parent. Accept the gap: the arbiter's ruling on F14 already reads \"Accept the gap. The entry's teardown once neither the branch nor the pull request holds applies to an ended review run. A halted review keeps its pair until the operator resumes it, which ends it through the subject-gone check, or cancels it.\", with the follow-up board note review-branch-ow-followup-9b92b1; a held finding closes only on an Added after Discussion entry of the decision record that says so, which is the parent's record to make. Or build it: give dobbyengine.RunView a fact that a review's subject is gone, read through reviewtask.TaskStands at the leftover teardown's backoff, and let leftoverKind return a kind for a halted review with it, removed locally as a landed review is."
prior:
  - id: F1
    status: resolved
    answer: hubReadoptSeams passes reviewedBranch as OriginBranch with AdoptLocal and AdoptOnly; readBranches lets a set OriginBranch win over PairTaskBranchOrOrigin; the broad flow test refuses an adopt-only add with no local records as ErrNotLive and re-makes one from local branches after origin deleted the reviewed branch.
  - id: F2
    status: resolved
    answer: shedrun.WriteReviewRecord and ReadReviewRecord add the run's review record, written in the create row before Add and staged by battenRunCommitPaths; IsReview reads it third; clearDoneRun reads it before the discard and restores it on a failed commit; TestReviewTask_PairStandsWhileOriginHoldsTheBranch clears a done review with pair and entry gone and compares both origins' refs.
  - id: F3
    status: resolved
    answer: The test writes the entry through boardengine.OpenHub, UpsertTask and SetStatus.
  - id: F4
    status: resolved
    answer: TestHeadOf unmarshals the recordings under internal/reviewtask/testdata, whose README names the command, date and API version.
  - id: F5
    status: resolved
    answer: taskFields uses boardengine.LabelResearch and the local constant is gone.
  - id: F6
    status: resolved
    answer: PushPairAnchored reads the mark after acquireTeardownShared; startRunPushers, dobbyRunViews and the catch-up push return on pairteardown.IsReview.
  - id: F7
    status: resolved
    answer: readUnderLock reads the records branch's origin record and sets CleanupOrphanFacts.SetAsideTag; CleanupOrphan tags locally and hands over no remote job, pinned by a tier0 row and the broad cleanup flow comparing origin's refs.
  - id: F8
    status: resolved
    answer: ArchiveOwnerTips skips a review pair, HandOverFacts.Review leaves out the pair's archives and words the notice, and removalOf sets Snapshot on a forced review removal; the owner-archive test checks no records tag of the review pair.
  - id: F9
    status: resolved
    answer: samplerSettingLookup answers sampler.land from IsReviewPair in loomcli's wired lookup, the only lookup the sampler rows' entry gates read; seededSettings is gone and TestWire_SamplerRecipe pins true over a written false.
  - id: F10
    status: resolved
    answer: Level answers (false, nil) for a marked pair from the local origin record alone, and the row ends Done with the pair standing.
  - id: F11
    status: resolved
    answer: File checks the profile through Deps.Profiles before any write, and TestFile has the unknown-profile row.
  - id: F12
    status: resolved
    answer: BuildView skips the cap branch for a review and holds it only by the plan-ahead bound; view_test.go has the row.
  - id: F13
    status: open
  - id: F14
    status: open
  - id: F15
    status: resolved
    answer: flight.review is set in startFirstPass and runsInFlight skips such a flight.
  - id: F16
    status: resolved
    answer: originTargets warns and continues on an unreadable mark under a hub scope and returns the error under a run scope.
  - id: F17
    status: resolved
    answer: File cuts a refs/heads/ prefix and takes the rest as a branch; the help and a TestFile row name the form.
  - id: F18
    status: resolved
    answer: FetchDefaultBranch's refspec opens with +.
  - id: F19
    status: resolved
    answer: subjectGone runs one read at a time on a goroutine that delivers to a buffered channel, and each wake reads it without blocking.
  - id: F20
    status: resolved
    answer: hubRunReader's taskBranchOnOrigin answers true for a standing review pair.
  - id: F21
    status: resolved
    answer: RunCommitsAhead returns false for a review pair and its doc comment says so.
  - id: F22
    status: resolved
    answer: The cancel and remove help, the NoSlot comment, the glossary row and the orphan notice carry the new wording.
  - id: F23
    status: resolved
    answer: The description keeps the cancel and cleanup sentence that F2 and F7 now bear out, states the test runs, and sets the blast radius to runs.
---

### [BLOCKING] The sampler.land key is a repeated literal

**Location:** `internal/loomcli/samplerwiring.go:65`

**Issue:** `samplerSettingLookup` intercepts the gate by comparing `key == "land"`, and `samplerengine.ConfigSpec` declares the same key as the literal `"land"` in its Categories map.
PATTERN-code-conventions asks for one named constant for a name that can go stale.
Here a stale copy does real harm.
If the key were renamed in samplerengine and the loomcli literal missed, the lookup would stop intercepting and the gate would read the template's `land: true`.
A review's Describe, PR-Review and Finalize would then run over the author's branch.
The module name next to it already goes through `samplerengine.ConfigSpec().Name`, so only the key is left as a literal.

### [BLOCKING] TestStanding_Stands stands in for fabricengine

**Location:** `internal/reviewtask/head_test.go#TestStanding_Stands`

**Issue:** `Standing.OnOrigin` is filled in production by `fabricengine.CodeBranchOnOrigin`, through `HubStanding`.
The test hand-writes that seam's answers, including the made-up failure `errors.New("no route to host")`.
PATTERN-test-stand-ins says a fake of a seam another module fills simulates that module, a test never hand-writes another module's output, and a module's error is provoked in the real module.
The `Heads` half may stay scripted: `HeadReader` is filled by reviewtask's own `githubHeads`, and `scriptedHeads` answers values of reviewtask's own `Head` type.
This round did not change this hunk.
The incremental rule keeps new findings to changed hunks, but the constraints section says every violation of a listed constraint is a BLOCKING finding and that a constraint wins over anything else in the prompt.
The focus directive also asks this question of this file, so the finding is raised here.

### [MEDIUM] The Merge danger entry still omits the records-branch push the ruling names

**Location:** `internal/pairteardown/leftover.go#RemoveOrphanPair`

**Issue:** The arbiter ruled that the fixer states, in the Merge danger entry, everything the ordinary orphan removal does on origin to a pair `lym pr review` made, including the records-branch push under the author's name.
The second bullet of `_lym/landing/summary.md`'s Merge danger section now says only that the dobby "archives their tips on origin".
The code bears out the ruling's premise.
An unmarked pair goes through `ArchiveOwnerTips`, then an ordinary, non-local `td.Run`, whose archive step pushes the weft branch, named after the author's branch.
F13 was ruled in scope, so it is carried with the class consistency.

### [LOW] A halted review keeps its pair, and the held finding has no settling entry

**Location:** `internal/dobbyengine/leftover.go#leftoverKind`

**Issue:** F14 was held by the parent.
The arbiter's ruling accepts the gap and files a follow-up note, and no added entry of the decision record settles the finding.
A held finding closes only on such an entry, so it is carried as a decision for the parent, with the ruling quoted.

## Focus answers

- **Push, archive and delete paths for a review pair.**
  Re-adoption passes the reviewed branch, never the slug's branch.
  Without a local records branch the re-add is refused, and with one the add keeps or regains the mark.
  `PushPairAnchored` reads the mark under the teardown lock.
  `coalescePushSides`, `runpusher.Start`, `RunCommitsAhead` and `TipsOnOrigin` skip a marked pair.
  The cleanup sweep reads the mark from the records branch's own origin record, so it holds with no pair and no board entry.
  `ArchiveOwnerTips` and the hand-over leave the pair out.
  `removalOf` makes every removal local.
  `discardTaskBranchIfPresent`, the cancel and `fabricCleanupDeps` ask `pairteardown.IsReview`.
  It answers from the board entry and then the run's review record once the pair is gone, and from the review record alone once the board entry is gone too.
  `clearDoneRun` reads that record before it removes the run directory.
  No gap found at BLOCKING.
- **Worktree-Teardown's Level.**
  For a marked pair it reads only the local origin record, with no network or GitHub read under the prime lock.
  It answers not level, so the row ends Done with the pair standing for the dobby's `landedPairStays`, which holds no prime lock.
  The only failure left under the lock is an unreadable local origin record, which ends the row Stuck as any Level error does.
  Not a defect.
- **sampler.land.**
  The sampler rows' entry gates read only loomcli's wired lookup.
  The other `configreg.SettingLookup` callers in battencli, orchcli and fabriccli read other keys.
  That lookup answers `!IsReviewPair`, and only an add with `OriginBranch` writes the mark.
  An ordinary sampler task always reads `land` true, so it cannot end done without landing.
  Not a defect.
- **Tests.**
  `review_integration_test.go` writes the board through boardengine's writer and the review record through shedrun's.
  `TestHeadOf` reads recordings.
  `TestStanding_Stands` is raised as F25.
  The review task's label is `boardengine.LabelResearch`, declared once.
  The new key literal is raised as F24.

## Rejected

- `fabricengine.addRead.readBranches` sets `originAbsent: true` for a named origin branch rather than handing the core a fact of its own.
  That hunk did not change this round, and PATTERN-fabric-core leaves to the engine which phase reads which field, so it is not raised.
- `coalescePushSides` reads the review mark before any teardown lock, where `PushPairAnchored` now reads it under one.
  A coalesced push of a pair whose add has not yet written its record was not shown to be reachable, and the hunk is not BLOCKING on what was read.
- `TestSamplerSession_SubjectGone`'s second subtest waits on a real `time.After(5 * time.Second)`.
  The wait only bounds a failure path, which is not BLOCKING in an incremental round.
