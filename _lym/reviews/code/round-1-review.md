---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/beamcli/land.go#land
    summary: lym beam land now ends a beam's review under beam.pull_request review, but admits every lym agent session, where PATTERN-landing lets a review end only on the operator's word and the ending verb refuses every other agent session
    fix: "In internal/beamcli/land.go `land`, refuse a caller whose strand is neither empty (the operator's shell) nor an orch, before any read, with a refusal naming the way forward (tell the operator the beam's pull request waits for their review, which they end by approving or merging it on GitHub, or by having the orch run `lym beam land <slug>`). Read the strand in landCmd (internal/beamcli/cli.go) from os.Getenv(agentname.StrandNameEnv) and pass it into `land`, as loomcli's prContinueCmd does for prContinueVerb. Write the admission in beamcli the way `prContinueAdmitsStrand` in internal/loomcli/prcontinue.go does it (agentname.Parse, then agentname.MatchesRole(name.Role, string(agentconfig.RoleOrch))); that function is unexported, so it cannot be called from beamcli. Unverified: whether beamcli's imports may include agentconfig; if they may not, match the role through agentname alone. Add a TestLand row for a non-orch strand refused and an orch strand admitted. Add `lym beam land` to the review-ending rule in pattern/PATTERN-landing.md's Pull request mode section, beside `lym loom pr-continue`."
  - id: F2
    severity: BLOCKING
    class: decision
    origin: lens:code-affected-set
    location: internal/beamcli/land.go#openForReview
    summary: "lym beam ready now opens a pull request (prOpen, API.Create) and pushes and edits one (prUpdate), but PATTERN-github-auth allows only PR-Review, Finalize, `lym beam pr` and pair teardown to open, reopen, merge or close one; the board entry asks for the open, no Pattern-Departure trailer explains the gap, and no PATTERN change is declared"
    fix: "The constraint conflicts with the answer key, so the parent decides. Option one: keep the open in `ready` and amend PATTERN-github-auth in PATTERN.md to name `lym beam ready` among the verbs that open or update a pull request, which is a PATTERN change the run's record must declare. Option two: drop the prOpen and prUpdate calls from openForReview, and have `ready` under review refuse a beam with no pull request recorded, or one not at the beam's head, naming `lym beam pr open <slug>` or `lym beam pr update <slug>` and then `lym beam ready <slug>` again."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/land.go#landBeam
    summary: an awaiting-review reading after the dobby already asked for the landing reopens the closed episode, posting a review-wait notice while Finalize merges, then calling Land a second time
    fix: "In landBeam, before the `reading.AwaitsReview != \"\"` branch, return nil when reading.AwaitsReview is set and record.Land is a closed episode (record.Land != nil && !record.Land.Refused && !record.Land.ReviewWait). The episode then stays closed, as recordLand's doc promises. recordLand in this file is the only writer of LandState. Add a TestLandBeam subtest with the steps passing, then awaiting, then passing: assert one Land and no review notice."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/reinterpret.go#RenameRunSettingsValues
    summary: "an open merge task filed by the previous binary keeps run_settings beam.pull_request: merge-in on the board, which PrepareRunSettings now refuses through CheckLocalValues, so its Seed-Child fails; no reconcile step drops or reports the value"
    fix: "In RenameRunSettingsValues, which hubreconcile's walk calls on every walk (internal/hubreconcile/walk.go:456), delete beam.pull_request from the entry's beam settings when it is merge-in. Return a line saying the value was dropped because the per-task lookup now answers merge-in for a beam's merge task itself. Update the function's doc comment. Add a row to that function's test for a merge-in dropped with its line."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/template.yaml:6
    summary: the shipped beam template still offers merge-in as a value of pull_request, which every layer now refuses
    fix: "In internal/dobbyengine/template.yaml, drop \" or merge-in (none, a true merge keeping the merged commit)\" from the pull_request line's comment, so the list ends with trail. Use \"off (...) or trail (...)\" wording."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/tasksetting_integration_test.go#TestTaskSettingChain
    summary: no test pins that the chain builder marks a merge-task slug MergeTask; reverting hubgeom/tasksetting.go:74 passes every test while the merge task loses its true merge
    fix: "Make the test's chainPlace and placesOf helpers compare MergeTask. Add a row to TestTaskSettingChain with a board entry <beam>-merge-in whose project is a beam, and expect the head place to carry MergeTask true."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/land_test.go#TestLandBeam
    summary: no row pins that a Land refused after a review-wait notice still posts its refusal, the branch the diff narrowed from record.Land != nil to record.Land.Refused
    fix: "Add a TestLandBeam subtest with an awaiting step, then a passing step whose Land fails. Assert two notices, the review-wait one and then the refusal naming the Land error."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/pullrequestmode.go#ResolvePullRequest
    summary: "the doc comment the diff edits still says \"A beam always lands by squash on GitHub with no review\", and internal/landingshed/doc.go:8 still says a MergeAtOnce yes merges with no review; under review a beam now waits for the operator's approval before it lands; docs/overview.md's lym beam land entry also omits that the verb ends that review"
    fix: "In ResolvePullRequest's doc, replace that sentence with \"A beam's pull request is squash-merged on GitHub at once once its landing is asked for.\" In internal/landingshed/doc.go, change \"opened and squash-merged at once with no review\" to say it is squash-merged at once when the landing runs. In docs/overview.md, add to the `lym beam land <slug>` clause that it merges the beam into its parent at once and so ends a wait for the operator's review."
  - id: F9
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/beamcli/land.go#markReady
    summary: the board entry's proposal item 3 asks ready's way-forward line to state that the landing merges the beam's pull request into the parent; the line says only that the dobby lands the beam
    fix: "In markReady's way_forward, say that the dobby merges the beam into its parent, through its pull request when one is recorded. Keep the review clause. For example: \"the beam's dobby merges %s into its parent, through its pull request when one is recorded, once nothing works under it; under %s review it first waits until ...\"."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/beamcli/land.go#openForReview
    summary: a refusal from prOpen or prUpdate comes back wrapped under lym beam ready, but its way forward ends at `lym beam pr open <slug>` and never says to run `lym beam ready <slug>` again
    fix: "In openForReview, wrap both errors so the message ends with \"; then run `lym beam ready <slug>` again\", after the wrapped refusal's own way forward."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/land.go#openForReview
    summary: with a recorded pull request that is closed or merged and a pushed head behind the beam's head, prUpdate pushes the beam and rewrites the pull request's text before judgeRecordedPullRequest refuses it
    fix: "In openForReview's recorded branch, read the pull request's status through side.API.Status before prUpdate, and call prUpdate only when the state is pullrequest.StateOpen. Otherwise return the record unchanged, so judgeRecordedPullRequest gives its closed or merged refusal with nothing changed on GitHub. Add a TestMarkReady row with a closed recorded pull request behind the head, and assert no push and no Edit call."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/tasksetting.go#parentOfChain
    summary: "on a chain parentOfChain builds, every place after the head has Entry false, so a merge-suffixed head whose parent is a task pair passes isBeamMergeTask and lands by a true merge; isBeamMergeTask's doc claim that the one non-entry, non-prime place is a beam does not hold on that path"
    fix: "Drop the MergeTask mark from parentOfChain's place literal. lym beam merge-parent files its merge task on the board, so that task's chain comes from TaskSettingChainFromBoard, which keeps the mark."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: internal/landingshed/finalize_pr.go#beamModeUnreadableReason
    summary: "the line the diff edits repeats the value list as the literal <review|off|trail>, which went stale with this very change, where the new reinterpretation derives it from beamsetting.PullRequestValues"
    fix: "Build the placeholder from strings.Join(beamsetting.PullRequestValues(), \"|\") in beamModeUnreadableReason, as dobbyengine's ReinterpretPullRequestMergeIn does, and import beamsetting and strings there if the file lacks them."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/beamcli/land_test.go#TestMarkReady
    summary: "untested branches the diff adds: a blocked draft under review still refused; openForReview when prOpen or prUpdate fails; reviewWait when side.API is nil; the merge-in reinterpretation's unreadable-file line; a run_settings merge-in refused by LookupPullRequest"
    fix: "Add rows to the tests that own each branch. In TestMarkReady: a review row with Status Draft true and MergeableState blocked, expecting the refusal naming `lym beam pr update b`, and a review row whose Create answers an error, expecting a lym beam ready error. In TestReviewWait: a row whose side has a nil API, expecting an error. In TestReinterpretPullRequestMergeIn: a row with an unreadable beam.yaml, expecting the could-not-be-read line. In TestLookupTaskSettings: a chain whose head's RunSettings sets beam.pull_request merge-in, expecting a refusal naming [review off trail]."
---

### [BLOCKING] lym beam land ends a beam's review with no agent-session refusal

**Location:** internal/beamcli/land.go#land

**Issue:** The diff makes `lym beam land` the way to end a beam's review: its new help says it "ends that review and runs only on the operator's word", and the dobby's notice names it. PATTERN-landing says a review ends only on the operator's word, whatever the run's autonomy. Its background lists the ways a review ends: an approval, a merge, or `lym loom pr-continue`, and that verb refuses every lym agent session but the orch and the run's PR-Review session (`prContinueAdmitsStrand`, internal/loomcli/prcontinue.go). `land` checks no strand at all, so a task writer or any other agent session can end the beam's review. The pattern background is not updated to name the new verb.

### [BLOCKING] lym beam ready opens and updates a pull request against PATTERN-github-auth

**Location:** internal/beamcli/land.go#openForReview

**Issue:** PATTERN-github-auth: "only PR-Review, Finalize, `lym beam pr` and pair teardown open, reopen, merge or close a pull request". Under review, `ready` now runs prOpen, which calls `side.API.Create`, and prUpdate, which pushes and calls `side.API.Edit`. The board entry's proposal item 1 asks for exactly this, so the constraint and the answer key conflict. The constraint wins, no `Pattern-Departure:` trailer is on any commit of the range, and the directive declares no PATTERN change. Either way out is the parent's ruling.

### [MEDIUM] An awaiting reading reopens a closed landing episode

**Location:** internal/dobbyengine/land.go#landBeam

**Issue:** The AwaitsReview branch runs before the closed-episode check. After the dobby has asked for the landing, Finalize merges the parent into the beam again. The approval then no longer covers the new head, so reviewWait returns the URL. landBeam then posts "it waits at its pull request … for the operator's review" while Finalize merges that pull request at once, and records ReviewWait. On a later passing reading it calls Land again, against recordLand's contract that a closed episode is never acted on again.

### [MEDIUM] An open merge task's board run_settings merge-in now fails its run

**Location:** internal/dobbyengine/reinterpret.go#RenameRunSettingsValues

**Issue:** The previous binary's mergeParent wrote `beam.pull_request: merge-in` into the filed merge task's run_settings. CheckLocalValues now refuses that value, and PrepareRunSettings runs it at Seed-Child, so an open merge task filed before this change cannot start. The carry and the new reinterpretation touch worktree files only. PATTERN-config-layers' background says the walk renames a value no layer admits in the board's run_settings on every walk, and here nothing does.

### [MEDIUM] The beam template still offers merge-in

**Location:** internal/dobbyengine/template.yaml:6

**Issue:** The template comment of `pull_request` ends "or merge-in (none, a true merge keeping the merged commit)", a value every layer now refuses with an error.

### [MEDIUM] The chain builder's MergeTask mark has no test

**Location:** internal/hubgeom/tasksetting_integration_test.go#TestTaskSettingChain

**Issue:** `placesOf` and `chainPlace` drop MergeTask, so reverting `place.MergeTask = darnengine.IsMergeTaskSlug(slug)` passes every test. The merge task would then land through the beam's mode, losing the true merge the goal keeps.

### [MEDIUM] The refusal after a review wait has no test

**Location:** internal/dobbyengine/land_test.go#TestLandBeam

**Issue:** The diff narrowed the silent-retry guard from `record.Land != nil` to `record.Land != nil && record.Land.Refused`, so a Land refused after a review-wait notice is posted. No subtest runs an awaiting step followed by a failing Land.

### [LOW] ResolvePullRequest's doc and two docs still say a beam lands with no review

**Location:** internal/landingshed/pullrequestmode.go#ResolvePullRequest

**Issue:** The diff edits this comment but leaves "A beam always lands by squash on GitHub with no review." landingshed/doc.go still says a MergeAtOnce yes merges "with no review", and docs/overview.md's `lym beam land` clause does not say the verb ends the review.

### [LOW] ready's way-forward line does not say it merges into the parent

**Location:** internal/beamcli/land.go#markReady

**Issue:** Proposal item 3 asks the way-forward line to say that the landing merges the beam's pull request into the parent. The Long help says it, but the way_forward line says only "lands".

### [LOW] Wrapped pr open and pr update refusals never name ready again

**Location:** internal/beamcli/land.go#openForReview

**Issue:** A refusal from prOpen or prUpdate is wrapped under `lym beam ready`, but its way forward ends at `lym beam pr open <slug>`. Nothing tells the orch to run `lym beam ready` again, and the flag is still unset.

### [LOW] ready changes a closed or merged pull request before refusing it

**Location:** internal/beamcli/land.go#openForReview

**Issue:** When the recorded pull request's pushed head is behind the beam's head, prUpdate runs whatever the pull request's state. A closed or merged pull request is pushed to and has its title and body rewritten. judgeRecordedPullRequest then refuses it.

### [LOW] parentOfChain's MergeTask mark can mistake a task pair for a beam

**Location:** internal/hubgeom/tasksetting.go#parentOfChain

**Issue:** isBeamMergeTask takes a named, non-entry second place for a beam. On a chain parentOfChain builds, every place after the head is non-entry, so a merge-suffixed head off the board whose parent is a task pair lands by a true merge.

### [LOW] The value list is a literal in finalize_pr.go

**Location:** internal/landingshed/finalize_pr.go#beamModeUnreadableReason

**Issue:** The edited line hard-codes `<review|off|trail>`. This change shows how such a copy goes stale. The new reinterpretation builds the same list from `beamsetting.PullRequestValues()`.

### [LOW] Untested branches of the new review path

**Location:** internal/beamcli/land_test.go#TestMarkReady

**Issue:** These branches have no row that fails when they break:
- a blocked draft under review;
- openForReview's prOpen or prUpdate failure;
- reviewWait's nil API;
- the reinterpretation's unreadable-file line;
- a run_settings merge-in at LookupPullRequest.

## Rejected

- The lens code-tests finding that `beamLandReading` has no test: it is a thin wire through `hubLandDeps` to the real hub, and it is folded into no tested function. Its parts, `reviewWait` and `landBeam`, are each pinned by TestReviewWait and TestLandBeam. A test of the wire would need a real hub for a three-line pass-through.

## Notes

- Commit trailers: the Root-Cause of 4b3d133 names the value list the diff removes merge-in from. The Root-Cause of 6e15430 names the landing step asking at once under review, which the diff's wait removes. Both hold.
- No loosened check: the finalize queue test moves its merge-in row onto the mode seam, and it asserts the same outcome.
- `lym beam land` already existed and, per the scope lens, satisfies proposal item 2.
