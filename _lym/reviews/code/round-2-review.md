---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "Five scenarios were restored as steps of TestParentPush_FlowOverOneHub. Still untested: the dropped landing under a newer one refused until rebased, a removed pair not recorded again, a dropped run owned elsewhere reset and handed over, the SettleRefused hand-over of a run taken over on origin alone, and the beam's dropped-landing refusal with its lym fabric push step. No commit in c771b88ee..HEAD carries a Loosened-Check trailer."
  - id: F2
    status: resolved
    answer: "The Design decisions section now lists the dropped scenarios, says the others have no test, and no longer credits TestRun with the failed done write. The remaining overstatement of TestDecideParentPush's dropped-landing row is carried in F1, since that is a coverage gap."
  - id: F3
    status: open
    answer: "The arbiter ruling arbiter-r1-713d11 asks for after figures taken again at the branch's final commit and for reworded measurements. summary.md still says 'run alone on this machine', names fa47543c2 as the after commit, and still says the after figures predate the restored steps and were not taken again."
  - id: F4
    status: resolved
    answer: "The fixer's narrower renewal is accepted. A pusher killed at or past the deadline renews it, so it gets a full patience before the killed-only check. A renewal needs a pusher that is newly seen past the deadline, the same bound the existing killedAnother renewal has, so the wait is no less bounded than before."
  - id: F5
    status: resolved
    answer: "The single-seam bullet now says the study's group table says six, its redesign step says seven, the study names none, and this change folds six."
  - id: F6
    status: resolved
    answer: "The APusherAtOnce row uses fixtureProcessPatience. Without the at-once kill, the sh stand-in blocks on its held pipe until the cleanup's post-patience kill, so the elapsed time reaches 10 s and the endsBeforePatience check fails."
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/loomcli/parentpush_integration_test.go#TestParentPush_FlowOverOneHub
    summary: "Five parent push scenarios the fold removed still have no test anywhere. They are: a dropped landing under a newer one refused until rebased (payOwedSteps' !alone branch and pushParent's dropped blockers built through droppedRefusal), a removed pair whose dropped landing is not recorded again, a dropped run owned elsewhere reset and handed over (dropLanding's owed hand-over), the SettleRefused hand-over of a run taken over on origin alone, and the beam's dropped-landing refusal with its lym fabric push step. No runpusher test refers to droppedRefusal or entry.Dropped. TestDecideParentPush gets its dropped blocker built by hand, so the change description's credit to it for the dropped landing under a newer one covers only the blocker's effect, not the refusal's construction. No commit of the range carries a Loosened-Check trailer naming any of these removals."
    fix: "In internal/loomcli/parentpush_integration_test.go, add steps to TestParentPush_FlowOverOneHub, each over runs it adds with f.addRun. Take the bodies from c771b88ee's version of the same file, at least: (a) ADroppedLandingUnderANewerOneRefusesUntilRebasedAndARemovedPairIsNotRecordedAgain, from c771b88ee lines ~405-440, with its pairteardown.RemovePair call and the requireRefusal(\"rebase\", ...) assertions; and (b) ADroppedRunOwnedElsewhereIsResetAndHandedOver, from TestParentPush_BeamRunsOnThePrime, using f.setOwners with Beam and Takeover. Either restore the beam's dropped-landing step (requireRefusal(\"rebase\", \"`lym fabric push` in \")) and the SettleRefused origin-only hand-over as further steps, or add one commit with a Loosened-Check trailer. The trailer names each scenario left dropped and the measured cause: the summary's parent push figures, 35.4 and 46.0 s before against 14.4 and 20.1 s after. Then in _lym/landing/summary.md's Design decisions, credit TestDecideParentPush only with how a dropped commit holds back a newer tip, or move that scenario to the restored list. Unverified: that each restored step fails once the code it covers is broken. No mutation run was made, since this review writes no target file."
  - id: F2
    carries: F3
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md:79
    summary: "Ruling arbiter-r1-713d11 is not carried out. The Measurements section still says each call was 'run alone on this machine' and names fa47543c2, not the branch's final commit, as the after commit. It also keeps the two lines saying the after figures predate the restored parent push steps and were not taken again. The ruling orders those lines dropped and the after figures taken again at the final commit."
    fix: "At the branch's final commit, take two calls of lym gate test --tier 1 ./internal/loomcli with the package alone, reading the hub's gate status before each and noting which other runs held a slot. In _lym/landing/summary.md's Measurements section, replace the After column's figures (package time, TestHubEvents_WritingVerbsRecordOneEventEach, the parent push tests summed, tests discovered) with the new ones. Change 'Before is the fork base c771b88ee, and after is fa47543c2' to name the final commit. Replace 'run alone on this machine' with wording saying the package ran alone while another worktree's tier2 run shared the machine, if that is what the gate status shows. Delete the two lines beginning 'The after figures predate the parent push steps restored after review'. Keep the before figures as taken, per the ruling."
---

### [BLOCKING] Parent push scenarios still dropped without a test or a Loosened-Check trailer

**Location:** `internal/loomcli/parentpush_integration_test.go#TestParentPush_FlowOverOneHub`

**Issue:** Commit 8cbbc96cb restored five steps, each read and judged to assert the behaviour it names:
- the failed hand-over made again;
- the lost ledger recorded again past Finalize;
- RecordLanding over done, pruned and origin-lacking runs;
- the failed done write beside a later landing;
- the done write behind a refusing board origin.

Each step fails on a missing refusal record, landing entry or done write, so a broken path would show.
Five scenarios have no test at all.
Grep of `internal/runpusher/*_test.go` finds no reference to `droppedRefusal`, `Dropped` or a rebase refusal.
The plain dropped-landing-under-a-newer-one case is the most exposed of them.
Its `rebase` way forward comes from `droppedRefusal`, which `payOwedSteps`' `!alone` branch and `pushParent` both call (`internal/runpusher/parent.go:400`, `:560`).
The flow's remaining dropped step (`four`) has no newer landing, so it never reaches either call.
`TestDecideParentPush` takes a hand-built `dropped` blocker, so it pins only the blocker's effect.
`dropLanding`'s owed hand-over for a run owned elsewhere is a step that removes a pair, and it is now untested.
`git log c771b88ee..HEAD` shows no `Loosened-Check:` trailer.

### [MEDIUM] Measurements section does not carry out the arbiter's ruling

**Location:** `_lym/landing/summary.md:79`

**Issue:** The ruling in the decision record orders three things:
- the after figures taken again at the final commit;
- "run alone on this machine" reworded;
- the line about the after figures predating the restored steps dropped.

Lines 79–94 still hold the old wording and the fa47543c2 figures.
That commit predates the five restored flow steps, so the parent push figure no longer describes the branch's test.

## Focus departures

- "settle whether any restored step fails once the code it covers is broken": settled by reading each step's assertions against the `runpusher` code paths it drives. No mutation run was made, because this review writes no target file.
