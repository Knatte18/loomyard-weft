---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: internal/prreview/review.go#Review
    summary: "The review pair's records branch is still named fabriclayout.RecordsBranchName(<head>), the author's <head>-weft. Add adopts origin's <head>-weft when the author's own pair made it, and every removal of the review pair, `lym fabric remove pr-<n>` and pairteardown.RemoveOrphanPair alike, runs the teardown child's records push (fabriccore/teardownchild.go teardownRecordsSteps, fabricengine/remoteteardown.go pushRecordsBranch) under that name. The Wish's records bullet, records kept local or under a name that cannot collide with the author's branches, is still unmet; only the claims were corrected."
    fix: "Two choices; the fixer takes the first unless the parent has ruled. (1) Build what is missing, keeping the review pair's records off origin. (a) Add a removal of a review pair that runs with no origin step: pairteardown.Request{Local: true} reaches fabricengine.RemoveLocal, which pushes nothing and puts a local set-aside tag on the records tip. Route pairteardown.RemoveOrphanPair through it for a slug the prreview review-pair record names. Give the operator a verb for it, such as `lym pr remove <number>` in internal/prcli/cli.go; `lym fabric remove` has no local flag, since internal/fabriccli/remove.go sets Local only from an ended or owned-elsewhere verdict. Name that verb in place of `lym fabric remove` in Review's already-stands refusal, in the review Long and in internal/prreview/doc.go. (b) Correct the claims that removing the pair pushes its records branch. (c) In TestReview_MakesAPairOverTheHeadBranchAndOpensItsAgent, remove the pair through the new path and assert origin's records store holds no <head>-weft afterwards. Unverified: whether pairteardown can import prreview without an import cycle (prreview imports fabricengine, agentconfig, languageconfig, state and githubclient; I did not trace their imports), and whether any process in the pair, such as a lym verb the review agent runs, pushes the records branch outside a removal. (2) Accept the gap: keep <head>-weft adopted and pushed, with the corrected claims, which needs the run's parent to rule that the Wish's records bullet is waived. The record takes no new entry once Code-Review has begun, so that ruling cannot come from this fixer."
  - id: F2
    carries: F2
    severity: BLOCKING
    class: design
    location: internal/prreview/head_test.go#fakeHeads
    summary: "The tests still hand-write GitHub's answers above the code that reaches GitHub: fakeHeads and the github.PullRequest literals of TestHeadOf in internal/prreview/head_test.go, scriptedHeads in internal/prreview/review_test.go, and now stateHeads in internal/battencli/leftoverpairs_integration_test.go. stateHeads is a second package's own stand-in for the same boundary, and it stands in for prreview's reader, a repository module, which PATTERN-test-stand-ins forbids on both counts."
    fix: "Two choices; the fixer takes the first unless the parent has ruled. (1) Build what is missing. Give prreview an exported constructor of its GitHub reader over a *github.Client, such as HeadsFromClient(gh, owner, repo), and have OriginHeads call it. Bind every test's reader to an internal/testkit/ghrec Replay's Client over recordings of GET /repos/{owner}/{repo}/pulls/{number}, for an open same-repository, a closed, a merged and a fork's pull request, each naming its source. Run headOf over every such recording in a tier0 test. Delete fakeHeads, scriptedHeads and stateHeads; the battencli test fills dobbyOrphans's reader with prreview's reader over the replay. internal/testkit/ghrec/testdata holds only pull-request-edit.json today. The other recordings need a tier3 run against real GitHub that creates and closes pull requests, an outward act the operator runs, not the fixer. Unverified: whether ghrec's Replay serves a recording outside the pullrequest client's scenarios, since ghrec.go says its recordings are made while a pullrequest client drives a scenario. (2) Accept the gap: keep the hand-written answers until the recordings exist. That needs the operator's ruling, since the rule says no change adds a stand-in it forbids."
prior:
  - id: F1
    status: open
    answer: "Deferred by the fixer and no added entry rules on it. The records branch is still <head>-weft and is still pushed by every removal."
  - id: F2
    status: open
    answer: "Deferred by the fixer for want of recordings. The fix round added a third hand-written stand-in, stateHeads in battencli."
  - id: F3
    status: resolved
    answer: "addFailure words ErrBranchExists for the prime, with `git branch -D` or the worktree that holds the branch, and the review Long's refusal list matches."
  - id: F4
    status: resolved
    answer: "TestDobbyOrphans_KeepsAReviewPairWhosePullRequestIsOpen drives dobbyOrphans with records written by prreview.RecordPair: the open pair is kept, the closed one is listed and the entry of a pair that does not stand is never read. Its stand-in is carried under F2."
  - id: F5
    status: resolved
    answer: "The test reviews #10 after #7 and asserts the record holds both entries."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: "dobbyOrphans drops record entries whose slug no resolved worktree carries before OpenReviews runs."
  - id: F9
    status: resolved
    answer: "OpenReviews bounds the pass with one headReadTimeout and counts a pull request left unread as open."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
    answer: "RecordPair runs before Add, and a failed add joins forgetPair's result to the refusal."
---

### [BLOCKING] The review pair's records branch is the author's `<head>-weft` and every removal pushes it

**Location:** internal/prreview/review.go#Review

**Issue:** `Review` calls `fabricengine.Topology.Add` with `OriginBranch: head.Branch`.
`readBranches` (internal/fabricengine/add.go) then names the records branch `fabriclayout.RecordsBranchName(codeBranch)`, the author's `<head>-weft`.
When the author works from a lym pair, origin already holds that branch live, and the add adopts it.
Removing the review pair runs the teardown child whatever `--remote` says.
`fabriccore.TeardownChild`'s `teardownRecordsSteps` pushes the local records tip to `refs/heads/<head>-weft` whenever origin lacks that tip, through `pushRecordsBranch`.
That holds for `lym fabric remove pr-<n>`, whose ordinary request in internal/fabriccli/remove.go is not local, and for `pairteardown.RemoveOrphanPair`, which builds a `Request` with no `Local`.
So the review agent's records commits land on the author's records branch, or create a `<head>-weft` that the author's own pair later collides with.
The fix round corrected the Long, `doc.go` and the change description to say so, but the Wish asks for the opposite.

I also checked the code branch for the focus question.
The default removal passes `Remote: false`, so `RemovalJob` sets `DeleteTaskOnOrigin` and `DeleteWeftOnOrigin` false.
The author's code branch is never pushed, and is deleted on origin only under an explicit `--remote`, which is the operator's own request.
No finding there.

### [BLOCKING] GitHub's answers are still hand-written above the code that reaches GitHub

**Location:** internal/prreview/head_test.go#fakeHeads

**Issue:** `fakeHeads`, `scriptedHeads` and the `github.PullRequest` literals in `TestHeadOf` are unchanged.
The fix round for F4 added `stateHeads` in internal/battencli/leftoverpairs_integration_test.go.
That is a second package writing its own stand-in for the same outside boundary, in place of prreview's real reader, a repository module.
PATTERN-test-stand-ins allows a stand-in for GitHub only below the one module that reaches it, answering from recordings that name their source, with one stand-in per boundary.
The fixer could not record the closed, merged and fork answers without creating real pull requests, so this needs the recordings or a ruling.
