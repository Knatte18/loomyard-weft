# Decision record — loomcli-test-restructure

## Goal

Cut the git calls of `internal/loomcli`'s tests by restructuring the package:
the rules `internal/loomcli` decides move into `internal/loomcore` as tier0 rows,
the tests left in `internal/loomcli` are broad flow tests over shared hub templates,
and a test that asserts a rule a core row decides is deleted.
This record is the plan of the split: the board tasks it names build it, each over one test family.

## Scope

In:

- The tier1 and tier2 tests of `internal/loomcli`, their fixtures and hub templates.
- The rules `internal/loomcli`'s production code decides inline, moved into `internal/loomcore`, but for the goto guards D3 and D5 keep.
- Tier0 rows in `internal/runpusher` and `internal/landingshed` for a rule they own that a deleted `internal/loomcli` step alone asserted today.
- The builder call-site cap in `internal/loomcli/builderbudget_test.go` and the package's cost baselines.
- One new PATTERN entry that keeps the shape from eroding again.

Out:

- The tests of any other package, `internal/fabricengine` and the packages `test-git-call-sources` measures included.
- `internal/hubforge`'s template build itself: a cut of what one template build costs is shared fixture work across packages, which `test-git-call-sources` reports on.
- The git-bound reads `internal/fabricengine` and `internal/landingshed` make beneath the verbs, such as config, worktree and status listings: they are those engines' code.
- Any change to what a `lym loom` verb does: the split moves code and tests and keeps every verb's behaviour, refusal text and way forward.

## Decisions

### D1 — The split into seven tasks, in this order

The work splits into seven tasks, one per test family, each with its own files, so no two tasks that may run in parallel change the same file:

| Task | Family | `depends_on` |
|---|---|---|
| A `loomcli-shared-templates` | the hub templates and fixture cleanup every family uses | none |
| B `loomcli-queue-flows` | the landing queue and index-row flows | A |
| C `loomcli-parent-push-flows` | parent push and local landing | A |
| D `loomcli-reads-wiring-flows` | the reads and wiring families | A |
| E `loomcli-records-history-flows` | the records and history families | A, D |
| F `loomcli-await-pusher-flows` | await, parked runs, pusher and pre-push | A |
| G `loomcli-cost-target` | the package target, the builder cap, unused test exports and the PATTERN entry | B, C, D, E, F |

Each task B to F changes only the files D3 to D7 name for it, and adds its loomcore rules in new files of its own in `internal/loomcore`.
A task's Files cover every test file its bar's `-run` pattern selects;
the one exception is `fixtureprocesses_integration_linux_test.go`, which F's pattern selects and A owns.
`cmd/lym/filelength_test.go` holds the ratchet entries of `wiring.go`, `landingdeps.go` and `decision.go` on adjacent lines,
and each entry must equal its file's length, so D and E, which both lower entries there, run one after the other.
A row a task adds to `internal/landingshed` or `internal/runpusher` goes in a new test file of that task's own.
`internal/loomcli/export_test.go` and `internal/loomcli/builderbudget_test.go` are changed by A and G alone.
Tests outside every family, such as `TestLoomResumeReconcilesThenRefusesWithoutLiveDriver`, `TestHubEvents_WritingVerbsRecordOneEventEach` and the lint family, stay as they are.

Rationale: the measured counts in Constraints rank the families queue, parent push and local landing, reads and wiring, await, records and history.
A goes first because every family file registers or copies a template it changes.
B, C, D and F then share no file and run in parallel once A lands, E follows D, and G closes with the measured whole.
The table names the tasks' slugs; the filing of them is the parent's, from this Sketch.

### D2 — Task A: one hub template per hub shape, and no process outlives a hub copy

The package's tests copy one registered template per hub shape:
a pair hub, a beam hub, the runs hub of `runshub_helper_test.go`, the queue hub and the driver hubs of `smoke_helpers_test.go`.
Every family-named registration folds into those shapes.
A family that needs an extra pair or record adds it to its copy, or to the shared shape's registration when every user of the shape can take it.
A adds one copy helper to `internal/loomcli`'s test files.
It calls `hubforge.CopyRegistered` or `hubforge.CopyHub` and registers `waitForFixtureProcessesToExit` of `smoke_helpers_test.go` on the copy's test,
so the processes the copy's verbs left under it, a detached `lym loom pusher` included, end before the test does.
Every `hubforge.Copy*` call in the package's test files goes through the helper after A, the tier2 test files included, and A makes that change before B to F start.
Only some fixtures register that cleanup today, at tier1 (such as `hubevents_integration_test.go`'s) and at tier2.
The cleanup waits between its polls on a timer inside a select, not in `time.Sleep`:
`internal/testkit/costkit/costkit.go` documents that such a wait goes uncounted, so D10's tier1 sleep of 0 holds with the cleanup on every copy.
A's tier1 package count does not rise.
Files: the helper files `smoke_helpers_test.go` and `runshub_helper_test.go`, every test file that registers or copies a template,
`fixtureprocesses_integration_linux_test.go`, which pins the cleanup A changes, and `builderbudget_test.go` and `export_test.go` where the change reaches them.

Rationale: the 2026-12-10 study counted 6,133 of 16,334 traced tier1 git processes in template builds outside any test (commit 2e40ce8b3's message), and each family-named key is one more build per binary.
A run of the await family alone failed on a `lym loom pusher` its verbs started and the package's end outran (Constraints);
the await fixture registers no `waitForFixtureProcessesToExit`, so nothing ends that pusher within its test.

### D3 — Task B: the landing queue keeps one flow per wiring shape

The queue family keeps four flows, each one landing over one copy of the queue hub:
a run that lands alone, a batch, a failed batch that bisects, and an index row over real parents.
Every other subtest of `TestFinalizeQueue_ARunLandsAlone`, `TestFinalizeQueue_ABatchLandsItsRuns`, `TestFinalizeQueue_AFailedBatchBisects` and `TestFinalize_IndexRowOverRealParents` goes,
since `internal/landingshed`'s tests hold the queue's rules;
a rule one of them alone asserts gets a tier0 row in `internal/landingshed` first.
Files: the `finalize_queue_*_test.go` files.
B leaves `landingdeps.go` to D.

Rationale: the family costs 6,521 git calls for 18 tests and subtests, a third of the package,
and the 2026-12-10 study found its decisions proved a second time through the verb.
The goto guards of `internal/loomcli/finalizeguard.go` and `internal/loomcli/settledguard.go` stay where they are:
`finalizeDirtGuard` and `settledSegmentGuard` already take their reads as injected functions and are tested at tier0 (`finalizeguard_test.go`, `settledguard_test.go`).
The dirt refusal's text is `landingshed.DirtyParentRefusal`, which `internal/landingshed`'s own Finalize renders too,
and `settledSegmentGuard` reads `shedadapters.SettleLive` lazily, only for a target in a review segment.
No `finalize_queue_*` test calls either guard, so moving them would cut no git call.

### D4 — Task C: parent push and local landing keep the flows that need a real origin

Parent push keeps two flows: a landing pushed to a real origin, with a held one settling with its done write,
and a beam member's landing pushed through the beam's own target.
The dropped, unrecorded and owned-elsewhere cases go, with a tier0 row in `internal/runpusher` first for any of them `TestDecideParentPush` and `StandingFailedPush`'s rows lack.
`TestLocalLanding_FlowOverOneHub` keeps the steps that need a real merge and a real origin;
a step that asserts a `internal/landingshed` rule goes, with a tier0 row there first when none holds it.
Files: `parentpush_integration_test.go`, `landlocally_integration_test.go`, `landingparentpush.go` and C's new row files.
C leaves `landingdeps.go` to D.

Rationale: the parent push rules are `internal/runpusher`'s pure functions already, and only the push over a real origin needs a hub.

### D5 — Task D: the reads and wiring seams leave their rules to loomcore

The rules `internal/loomcli/wiring.go`, `internal/loomcli/landingdeps.go`, `aheadwiring.go` and `pawlwiring.go` decide between their reads, such as a pathspec, an ordering of commits and records, or a failure kind, move into `internal/loomcore` with tier0 rows.
The `readsfamily_*` and `wiringfamily_*` tests keep one step per seam kind that reads a real path, entered as D9 says, and drop every step a core row now decides.
The real-merge step of the ahead await is F's; D keeps no step of it.
`aheadCheckGotoGuard` and `codeBranchHoldsOwnCommit` in `aheadwiring.go` stay as they are:
the guard already takes its read as an injected function, and F's `aheadawait_integration_test.go` and `settledguard.go` call both.
Files: those four production files, the `readsfamily_*`, `wiringfamily_*` and `wiring_*` test files, and `cmd/lym/filelength_test.go`.

Rationale: the two families cost 2,228 and 1,558 git calls, and the study found a decision core left in `internal/loomcli` for three wiring seams.
The moves shrink `wiring.go` and `landingdeps.go`, which the file-length ratchet lists.

### D6 — Task E: the records and history rules move to loomcore

The way-forward choice of `internal/loomcli/decision.go` (the `decisionWay*` family), the record-replace trailer reading left in `projectrecord.go`,
and the approve and seed row tables move into `internal/loomcore` with tier0 rows, out of the files they sit in.
The `recordsfamily_*` and `historyfamily_*` tests keep the steps that need a real commit, rename detection or a merge base, and drop the rest.
Files: `decision.go`, `decisioncmd.go`, `projectrecord.go`, the `recordsfamily_*` and `historyfamily_*` test files,
`arrasrecord_integration_test.go`, `bootstrapheal_integration_test.go`, `stencilpins_integration_test.go`, `sharedbootstrap_test.go`,
`recordhistory_test.go`, whose tier0 rows of the trailer reading move with that rule, `cmd/lym/filelength_test.go`,
and the files that use a moved function or constant, such as `ruling.go`, `driftwiring.go` and `decisionreplace_test.go`, for that use alone.

Rationale: these families cost 1,089 and 841 git calls; the study found their row tables and path rules pure and still in `internal/loomcli`.

### D7 — Task F: the await, park and pusher choices move to loomcore

The strand and park choices of `resume.go`, `gotoresume.go`, `start.go` and `parkwait.go`,
and the pause and skip verdicts of `pusher.go` and `prepush.go`, move into `internal/loomcore` with tier0 rows.
`TestAwait_*`, `TestPusher_SeamsOverAHubWithOnePair`, `TestPusherDeps_BoardPushCommitsTheBoardWrite` and `TestNewPrePushCheckSkip` keep the steps that need a real merge or a real push, the ahead await's real merge among them, and drop the rest.
F leaves the four tier2 tests' steps unchanged; A may change their registrations and copy calls under D2.
Files: those production files, `aheadawait_integration_test.go`, `parkedrun_integration_test.go`, `pusherfamily_integration_test.go`, `pusher_integration_test.go`, `pusher_test.go` and `prepush_skip_integration_test.go`.

Rationale: the await family costs 1,595 git calls and the pusher tests 723; `internal/runfsm` and `internal/loomshed` hold the run-state rules, so the tests here need a hub only for the merge and the push.
The tier2 tests' rules are tier0 rows already, and what they check needs live panes.

### D8 — No git read moves in process

No task adds an in-process read to `internal/gitrepo` or changes which client a read of `internal/loomcli` uses.
The reads of refs, HEAD, branches and upstreams `internal/loomcli/landingdeps.go` and `internal/runpusher` make already run through `gitrepo`'s go-git reads.
`internal/loomcli`'s own git-process read is `gitrepo.Repo.IsAncestor`, called in `internal/loomcli/landingdeps.go`, a history walk.
Its `CommitsNotIn` walks go through `internal/fabricengine`'s `HeadHoldsCommitsNotIn` (called in `aheadwiring.go`, `landingdeps.go` and `pawlwiring.go`), which Scope puts out.
Its other `gitrepo` reads (`ResolveSHA`, `RefSHA`, `HeadRef`, `CurrentBranch`, `CurrentSHA`, `UpstreamSHA`, `Upstream`) are go-git.
PATTERN-gitrepo-client-boundary keeps a read whose walk grows with history, or whose answer is git's own judgment, as a git process,
and `cmd/lym/gitrepoboundary_test.go` pins `IsAncestor` as run-bound.

Rationale: go-git v5.19.1, the version in `go.mod`, answers ancestry with its commit object's `IsAncestor` method in `plumbing/object/merge_base.go`,
which walks the parents of the second commit and decodes each, so a false answer walks the whole history; the boundary rule exists for that cost.
The git-bound reads beneath the verbs, in `internal/fabricengine` and `internal/landingshed`, are out of this task's scope.

### D9 — What the flow tests left enter through

A tier1 or tier2 test left in `internal/loomcli` enters through a `lym loom` cobra verb, a function `internal/loomcli` exports for `cmd/lym` or a shed,
a deps constructor the verb's wiring calls to build the seams it hands a shed or Finalize, such as the landing, drift, parent-lock or pusher deps,
or a `loomCLI` wiring member: a method the verb calls to build its seams, such as `arm`, `wire`, `verifySource` or `wireTreeScope`, or a seam field that wiring sets, such as `startPusher`;
never through a helper below such a constructor or member.
A test that asserts a rule a `internal/loomcore`, `internal/landingshed` or `internal/runpusher` row decides is deleted.
Tier0 tests of `internal/loomcli` that build facts by hand and run no git stay.

Bound: the constructors `landingDeps`, `driftDeps` and `parentLockDeps` stay a test entry because no tier1 verb reaches the seams they build, only `lym loom drive` with a live driver at tier2.
`driftRecordsDeps` is not among them, since `lym loom goto` onto a drift row reads through it.
The pusher deps sit behind `lym loom pusher`, which tier1 verbs start detached, so no test reads their result through the verb that started it.
A constructor is the surface the shed consumes, so a test through it proves the seam reads the real paths, and nothing below it;
a test through a wiring member proves that wiring, and nothing below it.

Rationale: the task's aim 3; a flow through the wiring surface proves the wiring, which is all a hub is needed for.

### D10 — Targets the cost ratchet holds

The package's targets, read from `lym gate report`'s `package_costs` after G's landing,
under the counters `internal/testkit/costkit` has at this record's base:

| Tier | Git calls | Processes | Tmux servers | Sleep seconds |
|---|---|---|---|---|
| tier1 | at most 10,000 | at most 10,000 | 0 | 0 |
| tier2 | at most 12,700 | at most 12,750 | at most 4 | no rise past the ratchet's allowance over today's baseline of 16 |

A tier2 run holds the tier1 tests too, so tier2's figures are tier1's plus the four tier2 tests.
Each task's landing lowers the baselines its change beats, as the ratchet does; tier1 has no baseline today, and the first landing sets it.
No task of the seven states a `lym gate baseline raise` for `internal/loomcli`; a rise `gate-package-rat-followup-6a6f0c` states for its new counters is that task's.
A family that measures over its bar after its cut drops further steps of its own family rather than raise the bar.
G cuts further steps of any family when the package is still over D10's tier1 figures once B to F have landed,
removes the `internal/loomcli/export_test.go` exports no test uses any more,
and sets the builder call-site cap in `internal/loomcli/builderbudget_test.go` to the count its scan then finds.

Rationale: the family bars in Acceptance criteria sum to about 11,700 measured alone, and the shared templates make the package total lower than that sum.
Tier2 adds the four tier2 tests, whose steps D7 leaves unchanged.

### D11 — A PATTERN entry for the loom core

G adds `PATTERN-loom-core` to `PATTERN.md` with a background file under `pattern/` that states:
the core's input is the facts the verb read and its output a result the verb acts on;
`internal/loomcli`'s tests are broad flows as D9 states, under the builder cap;
a rule a landing or push engine owns, such as `internal/landingshed`'s or `internal/runpusher`'s, is tested there, and a `internal/loomcli` test of it is deleted too;
a goto guard, whose refusal text or lazy read belongs to another package, stays in `internal/loomcli` as a function over injected reads with tier0 rows, as D3 and D5 keep them.

Rationale: earlier single-run cuts of this package did not hold: the families step of 2e40ce8b3 raised a traced tier1 count from 15,587 to 16,334 git processes, and costkit counts 19,376 git calls today.

### Added after Discussion (arbiter, 2026-12-17): D8 answers aim 2: no read moves in process, and the engines reads stay out of scope (F10)

Decision: D8 stands as the answer to aim 2 of the board entry, and no read beneath the verbs is added to this split. The git-bound reads of `internal/fabricengine` and `internal/landingshed` stay out of scope, as Scope says. Edit to make in this record: delete the first bullet of Open risks, the one that begins "Aim 2 of the entry, reads moved in process, yields no change under D8".

Rationale: The entry asks the Discussion to settle which git reads move in process and which must stay git processes, so "none" is an answer it allows when the code shows it. The code does: `ResolveSHA`, `RefSHA`, `HeadRef`, `CurrentBranch`, `CurrentSHA`, `UpstreamSHA` and `Upstream` of `internal/gitrepo` already read through go-git, and `IsAncestor` and `CommitsNotIn` are history walks. PATTERN-gitrepo-client-boundary keeps a walk that grows with the history, and a ref, config or worktree listing, as a git process, so the listings beneath the verbs may not move either. The entry restructures `internal/loomcli`; the engines are other packages.

### Added after Discussion (arbiter, 2026-12-17): Task A depends on autonomy-two-levels, so the whole split runs after both autonomy tasks (F11)

Decision: Task A `loomcli-shared-templates` depends on the board task `autonomy-two-levels`, which itself depends on `run-machinery-core`. Tasks B to G follow through A and get no further edge. Edits to make in this record: in the table of D1, replace the `depends_on` of A, "none", with "`autonomy-two-levels`"; add to the Rationale of D1 the sentence "A waits for `autonomy-two-levels`, and through it `run-machinery-core`, since both change files of `internal/loomcli` that A and D change."; delete the second bullet of Open risks, the one that begins "`run-machinery-core` changes about 110 lines", with its continuation lines. Mark Q7 of the question ledger in `support-log.md` as answered by this entry.

Rationale: The entry asks for `depends_on` set so no two parallel tasks change the same files. `run-machinery-core` removes the accept-held branches and the beam-drained row, which `internal/loomcli/wiring.go` and `pawlwiring.go` read, both files of D. The rows that test them, and the level off that `autonomy-two-levels` removes, sit in `wiringfamily_autonomy_test.go` and `wiringfamily_pairhub_test.go`, which A edits for its copy helper and D cuts. So the overlap starts at A, not at D, and one edge on A covers D, E and F. The edge goes on this split because those two tasks are filed and released already, while the tasks of this split are not filed yet. The files of F use nothing of the settlement table, so F needs no edge of its own.

### Added after Discussion (parent, 2026-12-17): Aim 2 answered by D8; engine reads stay out

Decision: D8 answers aim 2: loomcli's own reads are go-git already or IsAncestor, which stays in git. The git reads in fabricengine and landingshed beneath the verbs stay out of this task's scope.

Rationale: Narrower reading at full autonomy. The research task test-git-call-sources splits each package's git calls into fixture building and code under test, and its report decides where those engine reads are cut.

### Added after Discussion (parent, 2026-12-17): D, E and F wait on run-machinery-core and autonomy-two-levels

Decision: Tasks D, E and F depend on run-machinery-core and autonomy-two-levels, and rebase onto their wiring.go changes; D1's depends_on column says so.

Rationale: Both tasks are released ahead in the queue and their bodies name lines in wiring.go; moving rules out from under them would leave them stale. The restructure parts move rules after they land.

## Constraints

- Measured on 2026-12-17 in this Discussion, on neve, at this worktree's base, through `lym gate test --wait --tier 1 ./internal/loomcli -- -run '<family pattern>'`;
  the figure is the `git_calls` of the `lym test cost:` line the test binary prints, and each run printed a fresh line, so none was carried:
  queue (`TestFinalizeQueue_|TestFinalize_IndexRow`) 6,521 git calls;
  parent push (`TestParentPush_`) 3,636;
  reads (`TestReadsFamily_`) 2,228;
  local landing (`TestLocalLanding_`) 1,768;
  await (`TestAwait_`) 1,595;
  wiring (`TestWiring_`) 1,558;
  the other tier1 tests (`TestBrokerRunCmd_|TestHubEvents_|TestNoticeSeams_|TestPRReviewGateFailureMail|TestLoomResumeReconciles|TestLoomVerbsOverABadReedPair`) 1,137;
  records (`TestRecordsFamily_|TestDecisionAdd_ArrasRun|TestSeedAndCommitBootstrap_`) 1,089;
  history (`TestHistoryFamily_`) 841;
  pusher (`TestPusher|TestNewPrePushCheckSkip|TestWaitForFixtureProcesses`) 723;
  lint (`TestLintVerbs_`) 208.
  The four tier2 tests alone at tier2 (`TestIntegrationDriverBootstrap_|TestIntegrationParkedRun_|TestSmokeDriverStrand_|TestSmokeProviderlessHubFlows`): 2,643 git calls, 2,681 processes, 4 tmux servers, 13 sleep seconds.
  No test in these runs slept at tier1.
- The package's `package_costs` at the same date: tier1 latest 19,376 git calls and 19,381 processes, no baseline; tier2 baseline 21,703 git calls, 21,746 processes, 4 tmux servers, 16 sleep seconds.
- The await family run alone exited 1 with every test passing:
  `tmuxkit` reported a `lym loom pusher --worktree … --board` process, under the `_bolt` of a `TestAwait_AheadAwaitParksMergesAndSettlesOverARealHub` hub copy, left running.
  The await fixture calls no `waitForFixtureProcessesToExit`; the pusher was started by the verbs under test, and the whole-package run passes.
  Why the run alone fails and the whole-package run passes is unknown.
  The code speaks against the longer run giving the pusher time to exit:
  a verb's pusher waits out its push interval, longer than any patience (`internal/loomcli/smoke_helpers_test.go:428-436`),
  and `afterRun` fails the package for a process of its run left at the end (`internal/testkit/tmuxkit/tmuxkit.go:191-198`).
  D2's cleanup kills a pusher under a hub copy whatever the cause.
- `internal/loomcore` imports only the standard library and does no I/O (PATTERN-leaf-packages); each new rule there has tier0 rows only.
- No test is replaced by a recording, snapshot or replay of git, a hub or a repository (PATTERN-test-stand-ins).
- `decision.go`, `wiring.go`, `landingdeps.go` and `checklist.go` are on the file-length ratchet in `cmd/lym/filelength_test.go`, which holds each entry at its file's line count, and may only shrink (PATTERN-file-length).
- Refusal texts and ways forward that move into `internal/loomcore` keep their words (PATTERN-refusal-way-forward).
- Which tests are written follows the shipped test-economy rule (PATTERN-test-speed).

## Auto-mode assumptions

- The order of B to F follows the measured counts; B, C, D and F run in parallel once A lands, and E follows D. The parent may serialize them without changing their content.
- D9 reads the entry's "exported verbs" as the cobra verbs, the functions `internal/loomcli` exports for its callers, the deps constructors the wiring hands a shed, and the `loomCLI` wiring members the verb calls; it applies to tier1 and tier2 tests, since a tier0 test runs no git.
- Aim 1's "rules into `internal/loomcore`" covers the rules `internal/loomcli` decides, but for the goto guards D3 and D5 keep; a rule `internal/landingshed` or `internal/runpusher` owns stays and is tested there.
- The family bars and the package target are set from the measured counts and the share of each family D3 to D7 keep, not from a trial cut.

## Open risks

- Aim 2 of the entry, reads moved in process, yields no change under D8: `internal/loomcli`'s own reads are go-git already, but for `IsAncestor`, a history walk the boundary rule keeps in git. The parent decides whether that answers the aim or names another read to move.
- `run-machinery-core` changes about 110 lines of `internal/loomcli`, `wiring.go` among them, removing accept-held branches and rewiring Bouncer predicates, and `autonomy-two-levels` about 50.
  Tasks D and F move rules out of those files and lower their file-length ratchet entries, so whichever lands second meets a moved rule and an entry that refuses growth.
  The parent decides whether D and F depend on those two tasks.

## Acceptance criteria

- D1: the record's table names seven tasks whose `depends_on` put A first, E after D and G last, and no two of B to F that may run in parallel name the same file; B and C leave `landingdeps.go` untouched, and each new `internal/landingshed` or `internal/runpusher` row sits in a file of its task's own.
- D2: after A, `internal/loomcli`'s tests register one template per hub shape, and only the copy helper calls `hubforge.Copy*`;
  each family pattern of Constraints, run alone three times through `lym gate test --wait --tier 1 ./internal/loomcli -- -run '<pattern>'`, exits 0 with no process left running;
  A's change description states the package's tier1 git calls before and after from the cost line, and the after figure is not above the before.
- D3: after B, the queue family (`-run 'TestFinalizeQueue_|TestFinalize_IndexRow'`) costs at most 2,600 git calls, stated before and after in B's change description.
- D4: after C, parent push (`-run 'TestParentPush_'`) costs at most 1,600 git calls and local landing (`-run 'TestLocalLanding_'`) at most 1,200, both stated in C's change description; a dropped parent push or local landing case has a tier0 row in `internal/runpusher` or `internal/landingshed`.
- D5: after D, reads (`-run 'TestReadsFamily_'`) cost at most 1,100 and wiring (`-run 'TestWiring_'`) at most 900 git calls, stated in D's change description; `wiring.go` and `landingdeps.go` are shorter, with their ratchet entries lowered.
- D6: after E, records (`-run 'TestRecordsFamily_|TestDecisionAdd_ArrasRun|TestSeedAndCommitBootstrap_'`) cost at most 700 and history (`-run 'TestHistoryFamily_'`) at most 500 git calls, stated in E's change description; `decision.go` is shorter, with its ratchet entry lowered.
- D7: after F, the await family (`-run 'TestAwait_'`) costs at most 1,000 git calls and the pusher tests (`-run 'TestPusher|TestNewPrePushCheckSkip|TestWaitForFixtureProcesses'`) at most 723, stated in F's change description; F leaves the four tier2 tests' steps unchanged, while A may change their registrations and copy calls.
- D8: no task adds a method to `internal/gitrepo` or a line to `cmd/lym/gitrepoboundary_test.go`'s pinned lists.
- D9: Review: each tier1 or tier2 test left in `internal/loomcli` enters through a cobra verb, an exported function, a wiring deps constructor or a `loomCLI` wiring member, and none asserts a rule a core row of `internal/loomcore`, `internal/landingshed` or `internal/runpusher` decides.
- D10: after G, `lym gate report`'s `package_costs` for `internal/loomcli` show the figures of D10's table at tier1 and tier2, stated in G's change description beside today's 19,376 and 21,703;
  the builder cap equals G's scan count; `export_test.go` holds no export without a test user; no `lym gate baseline raise` for `internal/loomcli` comes from the seven tasks.
- D11: Review: `PATTERN.md` holds the `PATTERN-loom-core` line of PATTERN changes, and its background file states D11's points.

## PATTERN changes

- `PATTERN-loom-core` — adds: Deciding a loom verb: a rule `loomcli` decides lives in `loomcore` as a function over facts the verb read, tested as tier0 rows; `loomcli` keeps reads and effects, tested by broad flow tests through exported verbs on shared hub templates, never by a test of a core row's rule.

## Notes for the plan writer

- `internal/fabricengine/snapshotread.go` and `internal/fabriccore` are the model for a rule over facts read once a phase.
- The 2026-12-10 study's loomcli section, `docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`, lists which of the queue family's cases `internal/landingshed`'s tests already hold.
