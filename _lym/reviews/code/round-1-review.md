---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/gatecli/budget_test.go#TestBudgetJudgment
    summary: "The new row hand-writes the answer to whether HEAD holds the landing commit through `commitsLacked: tt.lacked`, a stand-in for git that PATTERN-test-stand-ins forbids, so the ancestry read the fix rests on (`lacksCommit`, `fabricengine.CommitExistsAt`, `fabricengine.HeadContains`) is never driven by any test."
    fix: "In `TestBudgetJudgment`, drop the `lacked` field and the `commitsLacked: tt.lacked` seed from the `execution` literal. For the row that expects `LackedCommit`, build a real repository in the test (through `internal/hubforge`, or a hermetic git repository the run builds under `t.TempDir()`), with a commit that HEAD does not contain. Seed the baseline with `loweredBy` set to that commit's SHA, and set `e.location` to a `*lymcwd.Location` whose `HubPath` and `WorktreeName` join to that repository, since `lacksCommit` reads `e.location.WorktreePath()`. Add a second case in the same row set where HEAD does contain the seeded commit, so the finding keeps `costWayForward` and an empty `LackedCommit`. Unverified: whether `TestBudgetJudgment`'s fixtures can take a hubforge hub within the package's time budget; if they cannot, build the plain hermetic repository instead."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/gatecli/ratchet.go#checkCosts
    summary: "The Change asks that, before the check fails a package whose branch lacks the baseline's landing, it either merge the parent and re-run or judge against the merge base's baseline. The diff does neither: the finding still fails the run, gaining only `LackedCommit`, a line clause and the merge as its way forward. The commit carries no `Pattern-Departure:` trailer and the record has no ruling."
    fix: "Leave the code as it stands and defer this to the run's parent, who chooses one of two. (a) Accept the hand-back form, in which the gate names the merge and the sent-back run performs it, as building the Change's merge-and-re-run branch, and rule so with `lym loom decision rule`. (b) Build the missing action: the verify site that receives a budget-only result with `BudgetBaselinesBehind` set merges the parent branch and re-runs the verify before it hands back, or the baseline record keeps the value each landing set, so a branch that lacks a landing is judged against the value its merge base held."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/ratchet.go#lacksCommit
    summary: "`lacksCommit` counts a landing as lacked whenever HEAD does not contain it, without checking that the branch's parent holds it. The baseline record is hub-wide (`hubgeom.GateDir` under the hub's Bolt dir), but landings reach different parent branches, such as a beam's. So a run whose parent never receives the landing is told to merge a parent that does not hold it, and the line's claim that the parent holds that landing is false."
    fix: "In `lacksCommit`, read the run's parent branch the way `parentMergeBase` in `internal/gatecli/changereach.go` does (`fabricengine.ReadOrigin`, then `origin.ParentBranch`). Count the commit as lacked only when the parent branch contains it and HEAD does not, reading the parent's side through `fabricengine.IsAncestorAt(worktree, commit, <parent branch tip>)` or an equivalent fabricengine read. A commit the parent branch does not hold, or a worktree with no parent branch, counts as held, so the finding keeps `costWayForward`. Add the matching case to the F1 test row set. Unverified: how a parent branch name resolves to a tip through fabricengine's exported reads, since `fabric.MergeBase` takes the branch name directly; the fixer reads `fabricengine.Open` and its methods first."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/baseline.go#foldPackage
    summary: "`LoweredBy` is one value per package and tier, and any lowered judged count or any lowered or first CPU time on any host moves it. A finding therefore names a landing that never set the measure the run rose past, such as a septim CPU landing for a neve git-call rise. Since CPU noise moves it at nearly every landing that measures the package, a branch whose rise is its own is routinely sent on a wasted merge round."
    fix: "Replace `TierBaseline.LoweredBy` with a commit per measure: `CountsLoweredBy string` (json `counts_lowered_by`), set only when `judgedCounts` changes or the tier is first set, and `CPULoweredBy map[string]string` (json `cpu_lowered_by`), keyed by host and set only when that host's CPU time is first set or lowered. In `lackedBaselineCommit` in `internal/gatecli/ratchet.go`, take the finding's `Rises`: use `CPULoweredBy[finding.Host]` for a rise whose `Measure` is `gateslot.CPUMeasure`, and `CountsLoweredBy` for any other rise, and report the first such commit HEAD lacks. Update the `TestPackageBaselines` subtest's rows, which pin the old one-field meaning (the `c3`/septim row), and the doc lines in `internal/gateslot/doc.go`, `internal/gateslot/budgetrecord.go` and `internal/gatecli/budgetdoc.go` that name `lowered_by`."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Design decisions line says the change merges the parent branch rather than judging against the merge base's baseline. No code path in the range merges anything: the gate names the merge as a way forward and fails the run."
    fix: "In `_lym/landing/summary.md` under `## Design decisions`, replace the first bullet with: \"The gate does not merge. It fails the package as before, and its finding line and the hand-back name the merge of the parent branch as the way forward. Judging against the merge base's baseline was not built, since the record keeps only the current baseline per tier.\""
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/ratchet.go#lacksCommit
    summary: "`fabricengine.CommitExistsAt` reaches `gitrepo.Repo.SHAExists`, which returns false for any read failure, such as a repository open or pack sync error. A failed existence read therefore counts as lacked, unlogged, against the doc comment's claim that a failed read counts as held."
    fix: "In `lacksCommit`, drop the `CommitExistsAt` call and rely on `fabricengine.HeadContains` alone: `gitrepo.Repo.CommitContains` already returns false with a nil error for `plumbing.ErrObjectNotFound` (`internal/gitrepo/blobread.go`), so a commit the repository lacks reads as lacked, and any other error reaches the existing logged, counts-as-held branch. Unverified: that `HeadContains`'s empty-repository branch (`repo.HeadContains`) also returns false with a nil error for an unknown SHA; the fixer reads it before removing the call."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/baseline.go#foldPackage
    summary: "When a stated rise ends, `entry.Tiers = nil` makes every tier `!found`, so `LoweredBy` names the landing that raised the baseline. A branch lacking that landing is judged against a higher baseline, yet its finding says that landing replaced costlier tests and sends it to merge."
    fix: "In `foldPackage`, leave the landing commit unset on a tier rebuilt after an ended rise: set it only when `lowered && ended == nil`. Add a row to the `TestPackageBaselines` landing subtest where a raised package's task lands with a commit and the resulting baseline names no commit."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:384
    summary: "The PATTERN-test-speed background's cost-baseline section still says a touched package's cost finding is answered only by cutting tests or by `lym gate baseline raise`. It says nothing of a baseline naming its landing or of the merge way forward for a branch that lacks it."
    fix: "In `pattern/PATTERN-test-speed.md`, after the bullet that opens \"A package the change touches that rises past its baseline runs once more\", add a bullet stating that a baseline names the landing commit that last set or lowered it, and that a touched package's cost finding on a branch lacking that landing names the commit, with the merge of the parent branch as its way forward ahead of cutting tests or stating a rise."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:918
    summary: "The `lym gate report` verb doc lists what `package_costs` carries, including `raised_by`, but not `lowered_by`, which the report now emits because it serializes the whole `gateslot.TierBaseline`."
    fix: "In `internal/gatecli/doc.go`, beside the sentence naming `raised_by` in the `lym gate report` section, add that each tier's baseline carries `lowered_by`, the landing commit that last set or lowered it, absent when none is known. Follow F4's new key names if F4 is fixed first."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/landingshed/verifygate.go:606
    summary: "The `verdict` doc comment still says a budget-only halt names the way forward of cutting tests or stating a cost rise, while `BudgetAdviceReturning` now returns the merge of the parent branch when `BudgetBaselinesBehind` is set."
    fix: "In `internal/landingshed/verifygate.go`, change the comment line \"It names the over-budget packages and the way forward of cutting their tests or stating a cost rise.\" to \"It names the over-budget packages and the way forward: a merge of the parent branch for a package whose baseline's landing the branch lacks, else cutting their tests or stating a cost rise.\""
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The Merge danger section calls the door two-way, but the diff changes record formats another binary reads: `lowered_by` in the hub-wide cost baseline record, `lacked_commit` in the gate's run records, and the budget line other lym binaries parse."
    fix: "In `_lym/landing/summary.md` under `## Merge danger`, set the line to `**Door:** one-way`."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/ratchet.go#lacksCommit
    summary: "`lacksCommit` reads HEAD, but the gate judges the working tree. A worktree with the parent merged but not yet committed runs the cheaper tests while HEAD lacks the landing, so its finding tells it to merge a parent it already merged."
    fix: "In `lacksCommit`, also count the commit as held when the worktree's in-progress merge head contains it: read `MERGE_HEAD` through a fabricengine read and treat a commit it contains as held. If fabricengine exposes no such read, change the doc comment to state that an uncommitted merge counts as lacking the landing, and add the same caveat to `costMergeWayForward`: commit the merge, then re-run."
---

### [BLOCKING] The new test row hand-writes git's answer

**Location:** `internal/gatecli/budget_test.go#TestBudgetJudgment`

**Issue:** The row "a touched package past a baseline set by a landing the branch lacks fails with the merge as its way forward" passes `lacked: map[string]bool{"c0ffee": true}` into `execution.commitsLacked`. `lacksCommit` returns the cached value before it reads anything, so the test hand-writes what git would answer. PATTERN-test-stand-ins says "A test never puts a recording, a snapshot or a replay of earlier behaviour in place of git, a hub, a pair or the state of any repository", and that a test "runs real git over a hub or repository its own run builds". No test in the range drives `lacksCommit`, `CommitExistsAt` or `HeadContains` from the ratchet. The ancestry read the fix rests on is untested, and its failure modes (F6) went unnoticed. Under the constraints section, any violation of a listed PATTERN entry is BLOCKING.

### [MEDIUM] The gate names the merge but neither merges nor judges against the merge base

**Location:** `internal/gatecli/ratchet.go#checkCosts`

**Issue:** The board entry's `## Change` says that before the check fails a package, if the branch lacks the landing, it should "either merge the parent branch and re-run, or judge the package against the baseline the merge base held, and name that in the gate line". The diff keeps the failure: `checkCosts` appends the finding with `LackedCommit` set and the run fails as budget-only. Its third sentence asks the hand-back to name the merge, and that supports reading the merge as the sent-back run's step. So the diff can be read as building the merge alternative through the hand-back. Its first sentence is just as consistent with an action the gate takes itself. The code-scope lens raised this as BLOCKING scope. I keep it as a parent decision instead: the answer key admits both readings, the hand-back form is a sound design (a gate that merges into the branch it tests would mutate the tree under test), and only the parent can rule which reading holds.

### [MEDIUM] A landing on another parent branch sends the run to a merge that cannot bring it

**Location:** `internal/gatecli/ratchet.go#lacksCommit`

**Issue:** `settleBaselines` writes the hub's one record at `gateslot.BaselinesPath(hubgeom.GateDir(l))`, and `GateDir` is the hub's Bolt directory, shared by every worktree of the hub. Tasks land into their own parent branch: a beam's tasks land into the beam (`lym beam land` then lands the beam into its parent). A landing into beam B that lowers a package's baseline sets its `LoweredBy` to B's landing commit. A run whose parent is another branch never receives that commit by merging its parent. `lacksCommit` still reports it lacked, because it checks only HEAD. The finding line then says to "merge the parent branch, which holds that landing", which is false, and every re-run repeats it. The merge way forward is right only when the parent branch holds the commit.

### [MEDIUM] One landing commit per tier names landings that set other measures

**Location:** `internal/gateslot/baseline.go#foldPackage`

**Issue:** As the code-correctness lens ran it, `lowered` turns true on any judged-count lowering and on any first or lower CPU time on any host. The one `LoweredBy` per tier then moves at nearly every landing that measures the package, because CPU times are noisy. A finding for a neve git-call rise can name a septim CPU landing. A branch whose rise is its own is told it lacks that landing, and only learns the real way forward after a wasted merge-and-re-run round. The `c3`/septim row of the new `TestPackageBaselines` subtest pins this behaviour.

### [LOW] The change description says the change merges

**Location:** `_lym/landing/summary.md`

**Issue:** The Design decisions bullet "The change merges the parent branch rather than judging against the baseline the merge base held." describes no code in the range. The gate fails and names the merge; nothing merges.

### [LOW] A failed existence read counts as lacked

**Location:** `internal/gatecli/ratchet.go#lacksCommit`

**Issue:** `CommitExistsAt` returns `SHAExists`, which is `err == nil` over a go-git read (`internal/gitrepo/gitrepo.go`). A repository open or pack sync failure therefore reads as "commit absent", and `lacksCommit` reports it lacked without a log line. That sends the run to merge, against the doc comment: "A failed ancestry read is logged and counts as held, so the finding keeps its own way forward."

### [LOW] An ended rise records the raising landing as the one that lowered the baseline

**Location:** `internal/gateslot/baseline.go#foldPackage`

**Issue:** With `ended != nil`, `entry.Tiers = nil`, so each measured tier takes the `!found` path and `lowered` is true. `LoweredBy` then names the landing that raised the baseline, and a branch lacking it is told that landing replaced costlier tests.

### [LOW] PATTERN-test-speed's background omits the merge way forward

**Location:** `pattern/PATTERN-test-speed.md:384`

**Issue:** The background's cost-baseline section lists cutting tests and `lym gate baseline raise` as the only answers to a cost finding. The diff adds a third, the merge of the parent for a branch lacking the baseline's landing, and a baseline that names its landing. The background holds neither.

### [LOW] The report verb doc omits `lowered_by`

**Location:** `internal/gatecli/doc.go:918`

**Issue:** `lym gate report` serializes the whole `gateslot.TierBaseline` (`internal/gatecli/report.go:513`), so `package_costs` now carries `lowered_by`. The verb doc names `raised_by` and not the new key.

### [LOW] The landing verdict's doc names the old way forward only

**Location:** `internal/landingshed/verifygate.go:606`

**Issue:** The comment reads "It names the over-budget packages and the way forward of cutting their tests or stating a cost rise." The reason it documents now calls `BudgetAdviceReturning`, which returns the merge way forward when `BudgetBaselinesBehind` is set.

### [LOW] A two-way door over changed record formats

**Location:** `_lym/landing/summary.md`

**Issue:** The rubric makes a `two-way` call a finding when the diff changes a record or board format another binary reads. The diff adds `lowered_by` to the hub-wide baseline record, which every lym binary on the hub reads and rewrites, and `lacked_commit` to the run record. It also adds a `baselines behind` clause to the budget line that verify sites parse. The keys are optional and the records tolerant, so an older binary reads them. They are still format changes, and the door's call does not name them.

### [LOW] An uncommitted merge reads as lacking the landing

**Location:** `internal/gatecli/ratchet.go#lacksCommit`

**Issue:** The ratchet judges the working tree's tests, but `lacksCommit` reads HEAD. A worktree mid-merge, with the parent's cheaper tests already in its tree, is told to merge again. Verify sites refuse a dirty tree, so this reaches only a direct `lym gate test` call, which keeps it LOW.
