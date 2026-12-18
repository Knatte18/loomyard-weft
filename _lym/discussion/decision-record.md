## Goal

loomcli records, history, await and pusher rules into loomcore; package target, builder cap and PATTERN-loom-core

Takes: loomcli-core-landing-wiring landed: the copy helper and shared hub shapes of D2, the D5 rules in internal/loomcore and the lowered ratchet entries of wiring.go and landingdeps.go in cmd/lym/filelength_test.go. This part builds the record's tasks E, F and G of D1 in that order, as one run: the criteria's 'E's, F's and G's change description' all mean this part's change description, which states every figure each of those criteria asks for. D1 clauses built here: E's ratchet entry of decision.go lowered after D's; export_test.go and builderbudget_test.go change only under D10. The approve and seed row tables D6 names have no table of that name in the code; the nearest candidates are resolveSeedDriver, resolveSeedRecipe, loomSeedFor and bootstrapCommitPaths in sharedbootstrap.go, seedRecipe and planApprovedReader in decision.go, and approveDiscussion and seedDiscussedRecord in discussionrecord.go, which this part reads first and moves where they decide over read values.
Delivers: D6 whole: the decisionWay* choice of decision.go, the record-replace trailer reading of projectrecord.go with recordhistory_test.go's tier0 rows, and the approve and seed rules move into new internal/loomcore files; ruling.go, driftwiring.go and decisionreplace_test.go change for their use alone; the recordsfamily_* and historyfamily_* tests, arrasrecord_integration_test.go, bootstrapheal_integration_test.go, stencilpins_integration_test.go and sharedbootstrap_test.go keep the steps needing a real commit, rename detection or a merge base; decision.go's ratchet entry drops. D7 whole: the strand and park choices of resume.go, gotoresume.go, start.go and parkwait.go and the pause and skip verdicts of pusher.go and prepush.go move into new internal/loomcore files; the await and pusher tests keep the real-merge and real-push steps; the four tier2 tests' steps stay. D10 whole: further cuts while the package is over D10's tier1 figures, the unused export_test.go exports removed, and builderCallCap set to the scan's count. D11 whole: PATTERN-loom-core in PATTERN.md with its background file pattern/PATTERN-loom-core.md. D8 and D9 hold for every test this part keeps or cuts.
Exports: The new internal/loomcore functions of D6 and D7, each called from the decision.go, projectrecord.go, sharedbootstrap.go, resume.go, gotoresume.go, start.go, parkwait.go, pusher.go or prepush.go code it leaves, in this part.

## Scope

The part changes these packages:

- internal/loomcli (about 330 changed lines)
- internal/loomcore (about 1260 changed lines)
- cmd/lym (about 5 changed lines)
- pattern (about 40 changed lines)
- . (about 3 changed lines)

## Decisions

### D1 — The split into seven tasks, in this order

The work splits into seven tasks, one per test family, each with its own files, so no two tasks that may run in parallel change the same file:

| Task | Family | `depends_on` |
|---|---|---|
| A `loomcli-shared-templates` | the hub templates and fixture cleanup every family uses | `autonomy-two-levels` |
| B `loomcli-queue-flows` | the landing queue and index-row flows | A |
| C `loomcli-parent-push-flows` | parent push and local landing | A |
| D `loomcli-reads-wiring-flows` | the reads and wiring families | A, `run-machinery-core`, `autonomy-two-levels` |
| E `loomcli-records-history-flows` | the records and history families | A, D, `run-machinery-core`, `autonomy-two-levels` |
| F `loomcli-await-pusher-flows` | await, parked runs, pusher and pre-push | A, `run-machinery-core`, `autonomy-two-levels` |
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
A waits for `autonomy-two-levels`, and through it `run-machinery-core`,
since both change files of `internal/loomcli` that A and D change.
D, E and F name both tasks too, as the parent's added entry asks; the edge on A already orders them.
B, C, D and F then share no file and run in parallel once A lands, E follows D, and G closes with the measured whole.
The table names the tasks' slugs; the filing of them is the parent's, from this Sketch.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - four-pattern-entries-rewritten-without-decision (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: the record's table names seven tasks whose `depends_on` put A after `autonomy-two-levels` and first of the seven, D, E and F after `run-machinery-core` and `autonomy-two-levels`, E after D and G last, and no two of B to F that may run in parallel name the same file; B and C leave `landingdeps.go` untouched, and each new `internal/landingshed` or `internal/runpusher` row sits in a file of its task's own.
- D6: after E, records (`-run 'TestRecordsFamily_|TestDecisionAdd_ArrasRun|TestSeedAndCommitBootstrap_'`) cost at most 700 and history (`-run 'TestHistoryFamily_'`) at most 500 git calls, stated in E's change description; `decision.go` is shorter, with its ratchet entry lowered.
- D7: after F, the await family (`-run 'TestAwait_'`) costs at most 1,000 git calls and the pusher tests (`-run 'TestPusher|TestNewPrePushCheckSkip|TestWaitForFixtureProcesses'`) at most 723, stated in F's change description; F leaves the four tier2 tests' steps unchanged, while A may change their registrations and copy calls.
- D8: no task adds a method to `internal/gitrepo` or a line to `cmd/lym/gitrepoboundary_test.go`'s pinned lists.
- D9: Review: each tier1 or tier2 test left in `internal/loomcli` enters through a cobra verb, an exported function, a wiring deps constructor or a `loomCLI` wiring member, and none asserts a rule a core row of `internal/loomcore`, `internal/landingshed` or `internal/runpusher` decides.
- D10: after G, `lym gate report`'s `package_costs` for `internal/loomcli` show the figures of D10's table at tier1 and tier2, stated in G's change description beside today's 19,376 and 21,703;
  the builder cap equals G's scan count; `export_test.go` holds no export without a test user; no `lym gate baseline raise` for `internal/loomcli` comes from the seven tasks.
- D11: Review: `PATTERN.md` holds the `PATTERN-loom-core` line of PATTERN changes, and its background file states D11's points.

## PATTERN changes

- `PATTERN-loom-core` — adds: Deciding a loom verb: a rule `loomcli` decides lives in `loomcore` as a function over facts the verb read, tested as tier0 rows; `loomcli` keeps reads and effects, tested by broad flow tests through exported verbs on shared hub templates, never by a test of a core row's rule.

## Rulings

<!-- lym:ruling arbiter-r1-3b030a -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 1 at Code-Bouncer of run loomcli-core-records-await: The landed PATTERN-loom-core wording stands in place of the declared text, because the declared text does not fit under the overview's headroom line (internal/pattern/headroom.go). The background states D11's points. The fixer keeps the line as it is, apart from the 4-byte cut F3's ruling names. The fixer makes a commit whose body ends with the trailer "Pattern-Departure: PATTERN-loom-core — the overview line is a shorter wording of the declared text (it drops 'on shared hub templates', which the background states, and says 'a core rule' for 'a core row's rule'), because the declared text takes PATTERN.md past the 15,564-byte headroom line". The change description states the same departure.
<!-- /lym:ruling arbiter-r1-3b030a -->

<!-- lym:ruling arbiter-r1-49570e -->
- Ruled by arbiter on 2026-12-18, on finding F3, at round 1 at Code-Bouncer of run loomcli-core-records-await: Keep the rewrites of PATTERN-tent-git-writes, PATTERN-shuttle-provider-seam and PATTERN-strand-broker. Each background still holds the dropped detail. Revert the drop of "and dobby" in PATTERN-hub-events, both in PATTERN.md and in the opening line of pattern/PATTERN-hub-events.md, so each reads "from each verb's choke point and dobby;" as at the base. Make the 4 bytes of room the 10 restored bytes need past the 6 still free in the new PATTERN-loom-core line only, in PATTERN.md and in its background's opening line, by replacing "tested by broad flows through exported verbs" with "tested by broad flows via exported verbs". PATTERN.md must then measure at most 15,564 bytes. The commit message and the change description name the three kept rewrites as the room made for D11's line under the headroom line.
<!-- /lym:ruling arbiter-r1-49570e -->
