---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/loomcli/readsfamily_landing_test.go:109
    summary: The kept step CommitRecordCommitsTheRunsRecordAndPushesEachCommit enters through pullRequestDepsGuardedBy, a helper two levels below landingDeps, which D9 forbids
    fix: "In readsLandingSeamsStep's subtest CommitRecordCommitsTheRunsRecordAndPushesEachCommit, drop the `check` variable and the direct `pullRequestDepsGuardedBy(check, taskLocation, \"main\", true, &shuttleengine.Runner{})` call. Take `prDeps := deps.PullRequest` from the step's existing `deps := seamDeps(taskLocation, ...)`, which builds landingDeps, the D9 constructor (landingDeps -> pullRequestDeps at landingdeps.go:87 -> pullRequestDepsGuardedBy at :507). Make the production pre-push check skip through hub state instead of an injected closure. TestNewPrePushCheckSkip pins that a pair at Finalize skips it, so write the template pair's run status with Finalize as its current producer before the commits, and remove that status file in a t.Cleanup or at the step's end. Unverified: that newPrePushCheck reads that status at call time for this pair; that seamDeps's pushSkipped argument still lets CommitRecord push, which the step's origin-at-head assertions need; and that the status file does not change the later RecordLanding and GatherRuns steps. If no hub state lets the wired check skip while pushes stay on, keep the direct call and name the step in the change description as a D9 departure, with that reason."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/loomcli/wiringfamily_pairhub_test.go#TestWiring_SeamsReadConfigAndRecordsOverAPairHub
    summary: "The three Loosened-Check trailers of commit 4f384ace8 give a rule reason as their cause and no measurement, while D9 asks for the removals and no reachable figure names a cause"
    fix: "Leave the removals in place: the pairSlugOf slug assertions, the tent case of CommitRecord in readsfamily_landing_test.go, and the injected-name rows of wiringRunOwnerVerdict. Defer this finding to the run's parent, who either accepts D9's rule as the cause or files a board note for a measurement."
  - id: F3
    severity: LOW
    class: scope
    origin: handler
    location: internal/loomcli/landingdeps.go:408
    summary: D5 leaves two failure-kind rules in landingdeps.go, the Backstop ParentHolds pruned-chain-commit rule and TaskRemoteTip's absent-ref rule, while the same kind of rule in UpstreamLacks moved to loomcore
    fix: "Move the ParentHolds decision at landingdeps.go:408-415 into internal/loomcore, in landingreads.go beside ClassifyUpstreamRead. Add a function that takes whether IsAncestor failed, its answer and a lazy `commitExists func() bool`, asks commitExists only when IsAncestor failed, and returns the held answer and whether the error stands. Add tier0 rows to landingreads_test.go: a held commit, a commit not held, a failed read of a pruned commit read as not held with no error, and a failed read of an existing commit whose error stands. Do the same for TaskRemoteTip's `errors.Is(err, gitrepo.ErrRefNotFound)` -> no tip at landingdeps.go:371, or reuse ClassifyUpstreamRead's absent case if it fits. Keep the reads in landingdeps.go. Lower the landingdeps.go ratchet entry in cmd/lym/filelength_test.go if the file shrinks."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Design decisions
    summary: The change description does not account for the step the local landing flow gains, or for the halts row the autonomy test drops
    fix: "Under `## Design decisions` in _lym/landing/summary.md, add a bullet. It says TestLocalLanding_FlowOverOneHub gains ARefusedPushOfTheParentReadsAsRefusedWithItsWayForward, the wired ParentPushState seam's one step over a real push-failure record, needing no real merge. Add a second bullet. It says the renamed autonomy test drops its `autonomy: halts` row and keeps the `full` row, since the four keys it reads decide at every level. Change no figure."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/wiringfamily_pairhub_test.go#TestWiring_SeamsReadConfigAndRecordsOverAPairHub
    summary: "The trailer `Loosened-Check: PairSlugOfAnswersThePairAndNotThePrime` names a check that does not exist at the review base; the base check loosened is PairSlugOfAnswersEachWorktree, which no trailer names"
    fix: "Make a new commit, never an amend, whose message carries `Loosened-Check: PairSlugOfAnswersEachWorktree` with the same cause as 4f384ace8's pairSlugOf trailer. It may be an empty commit or ride with the fixer's next change."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/wiringfamily_pairhub_test.go:71
    summary: The doc comment says two steps take a hub of their own, but WebsterParentBranchReadsThePairsOriginRecord also runs on one, a fake temp hub from hubLocation
    fix: "In TestWiring_SeamsReadConfigAndRecordsOverAPairHub's doc comment, replace `Two steps take a hub of their own.` with `Three steps take a hub of their own.` Add a line saying the webster parent branch step reads a fake hub of its own with no origin record."
---

### [MEDIUM] A kept reads step enters below the landing deps constructor

**Location:** internal/loomcli/readsfamily_landing_test.go:109

**Issue:** D9 lets a tier1 test enter through a deps constructor the verb's wiring calls, "never through a helper below such a constructor or member".
`pullRequestDepsGuardedBy` has one production caller, `pullRequestDeps` at landingdeps.go:507, whose one caller is `landingDeps` at landingdeps.go:87.
The step calls `pullRequestDepsGuardedBy` directly with an injected skipping `prePushCheck`.
Commit 4f384ace8 ("the reads and wiring steps enter through wiring members and verbs") moved the other steps of this file onto `seamDeps`, but not this one.

### [MEDIUM] Loosened-Check trailers carry no measured cause

**Location:** internal/loomcli/wiringfamily_pairhub_test.go#TestWiring_SeamsReadConfigAndRecordsOverAPairHub

**Issue:** The rubric asks a `Loosened-Check:` trailer for a measured cause.
The trailers of 4f384ace8 give a rule reason for each removed assertion: the pair-slug text, the tent case of the record commit and the injected-name owner rows.
D9 asks for these removals, and no figure the fixer can reach names a cause, so the finding goes to the parent.

### [LOW] Two failure-kind rules stay in landingdeps.go

**Location:** internal/loomcli/landingdeps.go:408

**Issue:** D5 moves the rules the wiring decides between its reads, "such as ... a failure kind", into loomcore.
`UpstreamLacks` moved its ErrNoUpstream and ErrRefNotFound branches into `ClassifyUpstreamRead` and `CommitLacksUpstream`.
Two rules of the same kind stay in `landingDeps` with no tier0 row:
- the Backstop's `ParentHolds` reads an `IsAncestor` failure on a commit git pruned as not held (landingdeps.go:408-415);
- `TaskRemoteTip` reads `ErrRefNotFound` as no tip (landingdeps.go:371).

### [LOW] The change description omits two departures

**Location:** _lym/landing/summary.md#Design decisions

**Issue:** The description says `TestLocalLanding_FlowOverOneHub` "keeps its real-merge and real-origin steps".
The diff also adds `ARefusedPushOfTheParentReadsAsRefusedWithItsWayForward` (landlocally_integration_test.go:350), which reads the wired `ParentPushState` seam and needs neither a real merge nor a real origin.
The description's account of the autonomy test names only its rename and hub.
It does not mention that the `autonomy: halts` row is gone.

### [LOW] A Loosened-Check trailer names a check missing at the base

**Location:** internal/loomcli/wiringfamily_pairhub_test.go#TestWiring_SeamsReadConfigAndRecordsOverAPairHub

**Issue:** A trailer excuses only the check it names.
`PairSlugOfAnswersThePairAndNotThePrime` first appears in 3c978b4f6, inside the range.
The base test held `PairSlugOfAnswersEachWorktree`, and no trailer names it.

### [NIT] The pair-hub test comment miscounts the steps on hubs of their own

**Location:** internal/loomcli/wiringfamily_pairhub_test.go:71

**Issue:** `wiringWebsterParentBranch` builds its own location with `hubLocation(t, "pair", ".")` (wiringfamily_pairhub_test.go:295, hubfixture_helper_test.go:96-98).
So three steps run apart from the shared copy, not the two the comment names.

## Rejected

- Eager `tented()` in `pullRequestRecordCommitter` (landingdeps.go:621): it is now evaluated when a commit fails with `committed` true, but `tenting.Inside` only reads an environment variable (tenting.go:210), and the failed branch ignores the result. Nothing changes.
- Dropped queue, parent push and local landing steps without rows: the existing rows hold their rules.
  - finalize_queue_test.go:54 holds the dropped-landing re-lead, and :191 holds the rebuild.
  - finalize_queue_test.go also holds the conflict outcome.
  - finalize_landingrecord_test.go:152-158 holds the byte-identical row.
  - finalize_unlocked_test.go:184-197 holds the owed-ahead stop.
  - parent_settle_test.go:84 holds the record past Finalize, and run_test.go holds the interval rows.
- The code-correctness and code-scope lenses reported no findings, and their traces agree with the handler's reading of the moved rules and the decisions.
