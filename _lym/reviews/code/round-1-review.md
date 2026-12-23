---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:code-correctness"
    location: internal/landingshed/finalize_mergedbeam.go#landMergedBeam
    summary: "A merged recorded pull request is recorded as landed without checking that the local parent received the work, so a pull request merged into another base, a hub with pushes skipped, a parent with no upstream or a fetch that lacks the merge ends in Done with the beam's work missing from the parent."
    fix: "Four edits. (1) internal/pullrequest/client.go: add `Base string` (the base branch) and `MergeCommit string` (the commit the merge left on it, meaningful only for a merged pull request) to `Status`, and fill them in `(*Client).Status` from `pull.GetBase().GetRef()` and `pull.GetMergeCommitSHA()`. (2) internal/landingshed/finalize_mergedbeam.go: have `beamOnUpstream` also return the merge commit, and answer not landed when `status.Base` is not `fz.deps.ParentBranch`. (3) In `landMergedBeam`, for a recorded pull request, after `syncForMergedBeam` returns nil and before `landHeld`, go on only when `fz.parentHoldsWork()` is true or `fz.deps.IsAncestor(mergeCommit, \"refs/heads/\"+fz.deps.ParentBranch)` is true; otherwise return nil, so the deferred release frees the lock and the ordinary landing merges the work. `parentHoldsWork` alone is not enough, since it reads false once the parent changed the same lines after the merge. `IsAncestor` returns an error, not false, for a commit the repository lacks or an empty name, so log that error at Warn and return nil too. (4) internal/beamcli/land.go `mergedWithEveryCommit`: answer false when `status.Base` is not `side.ParentBranch`, so the dobby does not flag such a beam and `ready` does not pass its parent. Tests: the scripted merged statuses in internal/landingshed/finalize_pr_test.go and internal/beamcli/land_test.go then need `Base` and `MergeCommit`, and the merged rows of `TestFinalize_PullRequest` need `deps.IsAncestor`, which that file does not set today. Add one row there with a merged pull request whose merge commit the parent lacks after the sync, expecting the ordinary parent-side merge (`wantMerges: 1`)."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: internal/landingshed/finalize_mergedbeam.go#syncForMergedBeam
    summary: "A beam whose branch GitHub deleted after the merge, as with the automatic deletion of head branches, does not finalize on its own: the owner checks judge the missing code branch as `gone` and stop the landing, naming `lym fabric remove` as the way forward."
    fix: "Let a landing whose recorded pull request is merged with every beam commit pass one stop: an entry in state `EntryStopped` whose stopping branch is the code side (`Repo == fabriclayout.RepoCode`) in state `BranchGone`. Both calls that land it meet the stop, `ownerChecks(ctx, held)` in `syncForMergedBeam` and `ownerChecks(ctx, true)` in `landHeld`, so carry the fact to both, for example as a field of `Finalize` that `landMergedBeam` sets for the call and clears in its deferred function, read where `reportVerdict` is called in internal/landingshed/finalize_owner.go and in the held path's `reconcileVerdict`. Keep the ended, owned-elsewhere and every other stopped verdict, and still run the parent-owner check after it. Unverified: whether a step after Done, the records push or the pair teardown, also refuses a pair whose code branch is gone on origin; internal/pairteardown/runread.go reads `codeTip` and `owedPush` and is the place to check. If one does, add the same exception there or state the limit in the change description."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: "lens:code-affected-set"
    location: pattern/PATTERN-landing.md#Pull request mode
    summary: "The rule that only landingshed's one resolver decides whether a landing uses a pull request now contradicts the diff: a beam with none recorded whose tree equals the upstream's lands with none, the resolver and `beam.pull_request` unread, even under `trail`."
    fix: "Add one sentence after the first Rule of `## Pull request mode` in pattern/PATTERN-landing.md, before the `merge-in` lines: a beam whose work the parent's upstream already holds, as `## Parent lock` defines it, has nothing left to merge, so it lands with no pull request and the resolver is not asked. The code stays as it is, and the index line in PATTERN.md needs no change."
  - id: F4
    severity: LOW
    class: decision
    origin: handler
    location: internal/landingshed/finalize_mergedbeam.go#beamOnUpstream
    summary: "The goal's first item asks that a parent whose commits combine to the beam's tree lands without another merge, but with a recorded pull request still open the state on GitHub decides alone, so such a beam goes through a merge-in, a gate and an empty squash merge on GitHub."
    fix: "Choose one. Accept the gap: name it in `_lym/landing/summary.md` under the design decisions, since an open pull request is the operator's review and its merge settles it on GitHub. Or build it: in `beamOnUpstream`, when the recorded pull request is open, also ask `upstreamEqualsBeam(head)`; the landing then has to close that pull request on GitHub before `dropBeamRecord`, or it is left open with no record of it, and it must happen only after the review has ended."
  - id: F5
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: internal/beamcli/dobbybeamland.go#hubLandSeams
    summary: "The one-minute bound covers only the first GitHub read of an unflagged beam: while its landing keeps being refused, such as for an invalid description, every tick reads GitHub again in `reviewWait` and in `askLanding`, against the `about once a minute` internal/beamcli/doc.go states."
    fix: "Two edits in internal/beamcli/dobbybeamland.go. In `beamLandReading`, call `reviewWait` only when `deps.Ready` itself answered true, since a merged pull request ends that wait. In `hubLandSeams`, keep in the `ask` closure the last refusal per beam with its time, and return that same error without calling `askLanding` until `mergeWatchInterval` has passed. `landBeam` posts a refusal once and drops later ones, so a repeated error is silent; the cost is that a landing whose cause was fixed waits up to a minute."
  - id: F6
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/beamcli/pr.go:146
    summary: "For a merged recorded pull request `lym beam pr open` still tells the orch to run `lym beam ready`, after which Finalize lands the beam, though the dobby now flags and lands it by itself; the verb's help (internal/beamcli/cli.go:99) and internal/beamcli/doc.go:167 say the same."
    fix: "Reword `way_forward` at internal/beamcli/pr.go:146 to: `pull request #%d is merged; the beam's dobby lands the beam by itself once nothing works under it, and when it does not, run `lym beam ready %s`, which names what is missing`. In internal/beamcli/cli.go, change `a merged one is left for \"lym beam ready <slug>\", after which Finalize lands the beam` to `a merged one is left for the beam's dobby, which lands the beam`. In internal/beamcli/doc.go, change `A merged one changes nothing and names `lym beam ready <slug>`.` to say it changes nothing, since the beam's dobby lands the beam. The row `RecordedMergedChangesNothingAndNamesReady` in internal/beamcli/pr_test.go asserts that the answer holds `lym beam ready b`, which this wording keeps."
  - id: F7
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/beamcli/cli.go:305
    summary: "The `merge-parent` help says `lym beam ready` refuses while the parent holds commits the beam lacks, and internal/beamcli/doc.go:235 says it refuses while the parent is ahead; both are false for the squash commit this task lets through."
    fix: "In internal/beamcli/cli.go change `which refuses while the parent holds commits the beam lacks` to `which refuses while the parent holds changes the beam lacks`. In internal/beamcli/doc.go change `before `ready`, which refuses while the parent is ahead` to `before `ready`, which refuses while the parent holds changes the beam lacks`. The help edit adds no length."
  - id: F8
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/landingshed/finalize_pr.go#parentPushBlocks
    summary: "Three texts still describe only the old path: `parentPushBlocks` says GitHub would merge into a base that lacks a landing, though the merged landing calls it after GitHub merged; `Finalize.Call` says a local landing is never checked, though an equal-tree landing is; and `mergedButNotPulledReason` promises a landing through the parent-side merge that a beam no longer makes."
    fix: "In internal/landingshed/finalize_pr.go, reword the doc comment of `parentPushBlocks` to say it ends a landing that needs origin's parent branch while that branch's push is not done, and in its two messages replace the clause `so GitHub would merge into a base that lacks its landings` and `so GitHub would merge into a stale base` with `so origin's parent branch lacks its landings`. In `mergedButNotPulledReason`, end the message at `which finds the pull request merged and lands`. In internal/landingshed/finalize.go, change `A local landing is never checked: it lands on top of the owed one.` to `A landing that merges locally is never checked: it lands on top of the owed one.` No test asserts `would merge into` or `lands through the parent-side merge`."
  - id: F9
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: contracts/orchrole/role-beams.md:127
    summary: "The move procedure treats `lym beam ready` having run as the test of a flagged beam and asks a remote beam's orch whether it ran, but the dobby now flags a beam with no such run, so an orch can truthfully answer no for a flagged beam and the moved member never starts."
    fix: "In contracts/orchrole/role-beams.md, change `A beam on which `lym beam ready` has run never qualifies.` to `A beam flagged ready never qualifies, whether `lym beam ready` or its dobby flagged it.`, and change `ask that beam's orch with `lym creel post --expect-reply` whether `lym beam ready` ran` to ask whether the beam's worktree holds that ready record."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description does not name the changed test the verify call left unrun, `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in cmd/lym."
    fix: "Add to the paragraph that opens `To check by hand:` in _lym/landing/summary.md a sentence naming the test as not run by the verify call, with its call: `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'`."
  - id: F11
    severity: NIT
    class: consistency
    origin: "lens:code-affected-set"
    location: internal/beamcli/land.go:73
    summary: "The `landDeps` comment says only the pull request verbs and `ready` call a group that includes `MergedLacks`, which the dobby's landing read now calls too, and a comment names no callers under scribe:code-quality."
    fix: "Delete the line `// Only the pull request verbs and `ready` call them, and `merge-parent` calls ParentConflicts as well.` from the comment of `landDeps` in internal/beamcli/land.go."
---

The diff builds both goal points, and `TestFinalize_PullRequest`, `TestMarkReady` and `TestDobbyLandsABeamWhosePullRequestIsMerged` passed when I ran them.
It is blocked on one path: `Finalize` can report a landing whose work never reached the parent.

### [BLOCKING] A merged pull request counts as landed without the parent holding the work

**Location:** internal/landingshed/finalize_mergedbeam.go#landMergedBeam

**Issue:** For a recorded pull request, `beamOnUpstream` answers from GitHub's state and head alone, and `pullrequest.Status` carries neither the base branch nor the merge commit.
`syncParent` then returns no reason in several states where the local parent still lacks the work:
an upstream equal to the parent because the merge went into another base, a fetch that does not show the merge yet,
`PushSkipped`, and a parent with no upstream.
`upstreamEqualsBeam` guards the last two, and the recorded case does not.
`landHeld` goes on as if the parent held the work: `ownLandingCommit` falls back to the parent's head, that head is recorded as the landing, and `pushParent` answers Done.
The run then goes on to Beam-Down and the pair's teardown.
Before the diff the same input reached `parentHandle.Merge`, which added the missing work.
The merged rows of `TestFinalize_PullRequest` show the gap: they expect Done with no merge and no fast-forward, over a fixture whose parent never gains the work.
I did not trace whether the teardown has a guard of its own; the landing record is wrong either way.

### [MEDIUM] A deleted head branch stops the automatic landing

**Location:** internal/landingshed/finalize_mergedbeam.go#syncForMergedBeam

**Issue:** `JudgeBranch` in internal/fabriccore/originjudge.go reads a branch with no origin head as `BranchGone`, `BranchState.Stops` counts it as a stop, and `reportVerdict` turns it into a Stuck.
`landHeld` runs the same reconcile again, so passing the first check is not enough.
The ordinary landing had this stop before the diff, but goal point 2 asks that the merged beam finalizes on its own, and deleting the branch at the merge is a common GitHub setting.

### [MEDIUM] PATTERN-landing's resolver rule contradicts the equal-tree landing

**Location:** pattern/PATTERN-landing.md#Pull request mode

**Issue:** The new bullet stands under `## Parent lock` alone.
Read by itself, the resolver rule forbids what `landMergedBeam` does and what the `trail` row of `TestFinalize_PullRequest` asserts.
The diff's own bullet permits the landing, so I judge this as two texts that disagree and not as a broken constraint.
The sentence that the parent holds work only by ancestry has a merge task as its subject and does not conflict.

### [LOW] An equal tree with an open pull request still merges

**Location:** internal/landingshed/finalize_mergedbeam.go#beamOnUpstream

**Issue:** `lym beam ready` passes this parent, since merging it changes nothing in the beam.
`beamOnUpstream` then answers not landed for any state but merged, and the ordinary path runs.
The comment on `beamOnUpstream` and the new PATTERN bullet show the limit is deliberate, but the change description does not name it as a departure from the goal.

### [LOW] A refused landing reads GitHub on every tick

**Location:** internal/beamcli/dobbybeamland.go#hubLandSeams

**Issue:** `mergeWatch` bounds only the first `mergedWithEveryCommit`.
With a merged pull request and a standing refusal, each tick runs `reviewWait`, and `landBeam` calls `Land` again, which reads the status anew and fetches the parent.
A flagged beam already paid part of this.

### [LOW] `lym beam pr open` names a step the task removes

**Location:** internal/beamcli/pr.go:146

**Issue:** contracts/orchrole/role-beams.md now says a merged pull request needs no `ready`, while the verb, its help and the package doc still send the orch there.

### [LOW] The `merge-parent` texts state the old refusal

**Location:** internal/beamcli/cli.go:305

**Issue:** `ParentUnmerged` now asks whether merging the parent would change the beam, so a parent ahead by the beam's own squash commit is not refused.

### [LOW] Landing texts describe only a merge still to come

**Location:** internal/landingshed/finalize_pr.go#parentPushBlocks

**Issue:** `syncForMergedBeam` calls `parentPushBlocks` for landings that merge nothing on GitHub, so its halt gives a cause that is not true there.
The two other texts name a local landing and a parent-side merge as the old path had them.

### [LOW] The move procedure asks the wrong question of a remote orch

**Location:** contracts/orchrole/role-beams.md:127

**Issue:** `askLanding` calls `markReady` with no `lym beam ready` run.
The record check on this machine still works; only the question to another machine's orch can be answered wrongly.

### [LOW] The change description omits the unrun test

**Location:** _lym/landing/summary.md

**Issue:** The rubric's `Changed tests left unrun` names this test, and the description's account of what was not run does not.
My own call of it ran no test: the gate carried an earlier pass of this tree.

### [NIT] The `landDeps` comment lists callers and is now wrong

**Location:** internal/beamcli/land.go:73

**Issue:** The diff edited this comment block and left the line, which `mergedWithEveryCommit` in the dobby's landing read makes false.

## Rejected

- code-scope 1, the sentences cut from the `ready` help: the cut keeps the help under its length cap, internal/beamcli/doc.go still states the behaviour, and no reader of the help acts differently without it.
- The `Loosened-Check:` trailer gives no measured cause: the lock assertion moved to the opening of the parent pair and still fails when the landing runs without the lock, so nothing was loosened.
- `landMergedBeam` skips `changeStop`, the queue entry and the gate: the code is already on the upstream by the operator's merge, and a parent that holds the work was exempt from the stray-directory check before.
- A second pass after a crash: the local parent then holds the work, `syncParent` returns at once and `landHeld` finishes the landing again, and a dropped record falls back to the ordinary held path.
- A `CanLand` error, cached or not, blocks other beams or floods the log: `landBeam` logs it once per episode and returns nil.
- The dobby acting on a beam another machine owns: `markReady` and `land` both judge the owner before they write.
- `ParentConflicts` disagreeing with `ParentUnmerged`: a tip that conflicts never reads as held, so the two agree.
- The `two-way` door: the diff changes no record format or setting, and the pair removal it triggers is the existing landing's.
