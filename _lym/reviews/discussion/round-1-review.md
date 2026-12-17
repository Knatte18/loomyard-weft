---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D3
    summary: D3 moves the refusals of finalizeguard.go and settledguard.go into internal/loomcore, which imports only the standard library and does no I/O; the guards rest on shedengine, shedadapters.SettleLive (disk reads), loomrecipe, loomshed and landingshed.DirtyParentRefusal, are already functions over injected seams with tier0 tests, and no queue-family test reaches them, so the move breaks PATTERN-leaf-packages and cuts no git call
    fix: "In D3, delete the sentence \"The refusals of `internal/loomcli/finalizeguard.go` and `internal/loomcli/settledguard.go` move into `internal/loomcore` as functions over the facts the guards read, with tier0 rows.\" and take `finalizeguard.go`, `settledguard.go`, their tests and \"the callers of the two guards\" out of D3's Files line. In the D3 acceptance criterion, delete \"; `internal/loomcore` holds tier0 rows for each refusal of `finalizeguard.go` and `settledguard.go`\". State in D3's rationale that the guards stay: `finalizeDirtGuard` and `settledSegmentGuard` already take their reads as injected functions and are tested at tier0 (`internal/loomcli/finalizeguard_test.go:20`, `internal/loomcli/settledguard_test.go:20`); the dirt refusal's text is `landingshed.DirtyParentRefusal`, which `internal/landingshed`'s own Finalize renders too; `settledSegmentGuard` reads `shedadapters.SettleLive` lazily, only for a target in a review segment; and no `finalize_queue_*` test calls either guard. Add the guard move to support-log.md's Rejected alternatives with that reason."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D1
    summary: D1 says B to F share no file, but D5 (task D) and D6 (task E) both shrink ratcheted files, and cmd/lym/filelength_test.go requires each entry to equal its file's line count, so D and E both edit adjacent lines 41-43 of that one map in parallel; the guard callers D3 hands B also include F's aheadawait_integration_test.go:285, and settledGuard composes D's aheadCheckGotoGuard
    fix: "In D1's table, make E's `depends_on` read `A, D` (or D's read `A, E`), and add to D1 the sentence: \"`cmd/lym/filelength_test.go` holds the ratchet entries of `wiring.go`, `landingdeps.go` and `decision.go` on adjacent lines, and each entry must equal its file's length, so D and E, which both lower entries there, run one after the other.\" Correct D1's Rationale to say that B, C and F run in parallel once A lands, with D and E in sequence. F1's removal of the guard move from D3 clears the `aheadawait_integration_test.go` and `aheadwiring.go` overlaps. If F1 is not applied, give the goto guards, their callers (`drivewiring.go`, `arm.go`, `arbiter.go`, `arbiterconsume.go`, `cli.go`), `aheadwiring.go`'s `aheadCheckGotoGuard` and the `settledGuard` call in `aheadawait_integration_test.go` to one task."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D6
    summary: "The family bars' -run patterns select tests in files no task owns: the records pattern selects arrasrecord_integration_test.go, bootstrapheal_integration_test.go, stencilpins_integration_test.go and sharedbootstrap_test.go, which E's Files omit; the pusher pattern selects pusher_test.go (TestPusherDeps) and fixtureprocesses_integration_linux_test.go, which F's Files omit, and the second also pins the cleanup A changes under D2. The method of listing each task's files separately from its bar's pattern produced this"
    fix: "State in D1 that each task's Files cover every test file its bar's `-run` pattern selects. Then add `arrasrecord_integration_test.go`, `bootstrapheal_integration_test.go`, `stencilpins_integration_test.go` and `sharedbootstrap_test.go` to D6's Files. Add `pusher_test.go` to D7's Files. Add `fixtureprocesses_integration_linux_test.go` to A's files in D2, since A changes the cleanup it pins. Alternatively, narrow the D6 and D7 bar patterns in Acceptance criteria to the owned files, and restate the figure from the Constraints run of the narrower pattern."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D6
    summary: D6 rests on two false premises. The path classification the history reads apply is already in loomcore, called at subjects.go:55 (loomcore.ClassifySubjectPath) and subjects.go:91 (loomcore.PlanSubjectFiles). decisionreplace_test.go and recordhistory_test.go are tier0 only, so they have no step that needs a real commit and dropping steps from them cuts no git call
    fix: "In D6, delete \"and the path classification the history reads apply\" and drop `subjects.go` from D6's Files. In D6, replace \"The `recordsfamily_*`, `historyfamily_*`, `decisionreplace_test.go` and `recordhistory_test.go` tests keep the steps\" with \"The `recordsfamily_*` and `historyfamily_*` tests keep the steps\". Drop `decisionreplace_test.go` and `recordhistory_test.go` from D6's Files unless a moved rule's tier0 rows move out of them, and if so say that this is why they are listed."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D2
    summary: D2 has every hub copy end its leftover processes through the cleanup every hub copy goes through, but no such shared path exists. Copies are made at about 26 direct hubforge.CopyRegistered and hubforge.CopyHub call sites in the family files, waitForFixtureProcessesToExit is called at only a few, and hubforge, which is out of scope, cannot call that loomcli helper
    fix: "In D2, replace \"The cleanup every hub copy goes through ends the processes … through the cleanup `waitForFixtureProcessesToExit` in `smoke_helpers_test.go` does for the tier2 driver hubs today\" with a statement that A adds one copy helper in `internal/loomcli`'s test files. That helper calls `hubforge.CopyRegistered` or `hubforge.CopyHub` and registers `waitForFixtureProcessesToExit` on the copy. Every `hubforge.Copy*` call in the package's test files goes through it after A, and A makes that change in the family files before B to F start. Also correct \"for the tier2 driver hubs today\": tier1 tests call it too (`bootstrapheal_integration_test.go:27`, `resumerefusal_integration_test.go:31`, `hubevents_integration_test.go:58`)."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#Constraints
    summary: The await-pusher Constraint and D2's rationale explain the whole-package pass by the longer run giving the pusher time to exit, but the code contradicts that. waitForFixtureProcessesToExit's doc says a verb's lym loom pusher waits out its push interval, longer than any patience, and is killed at once. tmuxkit's afterRun kills and fails every process still referencing the run directory at the package's end. The cause is stated with no evidence and against the code
    fix: "In the Constraints bullet on the await family, replace \"Why that pusher outlives its test alone, and not in the whole package, is not pinned beyond this: the package's longer run gives it time to exit.\" with a statement that the cause is unknown. Cite `internal/loomcli/smoke_helpers_test.go:428-436` (a verb's pusher outlives any patience) and `internal/testkit/tmuxkit/tmuxkit.go:191-198` (afterRun fails a leftover process) as the evidence against the longer-run explanation. Add that D2's cleanup kills a pusher under a hub copy whatever the cause. In D2's Rationale, replace \"the whole package passes only because it runs long enough for that pusher to exit, and D3 to D7 shorten it\" with \"the await fixture registers no `waitForFixtureProcessesToExit`, so nothing ends that pusher within its test\"."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D10
    summary: D10 holds tier1 at 0 sleep seconds, but D2 puts waitForFixtureProcessesToExit on every hub copy. That cleanup polls with time.Sleep(fixtureProcessPoll) for up to fixtureProcessPatience (10s) whenever a process is left, and costkit counts time.Sleep sampled once a second. Today's 0 was measured with the cleanup on only a few tier1 tests, and the record gives no bound or evidence that the bar survives D2
    fix: "In D2, add that the copy helper's cleanup waits between polls on a timer inside a select, not `time.Sleep`. Cite `internal/testkit/costkit/costkit.go:13-14`, which documents that a wait on a timer inside a select goes uncounted, so D10's tier1 sleep of 0 holds. Alternatively, replace tier1's \"0\" in D10's table with \"no rise past the ratchet's allowance over the first landing's baseline\"."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D9
    summary: "D9 admits only a cobra verb, an exported function or a deps constructor as a test's entry, but the reads and wiring steps D5 keeps enter today through unexported loomCLI methods (c.startPusher at wiringfamily_pairhub_test.go:217, c.arm at :463, c.verifySource at wiringfamily_pairbudget_test.go:163, c.wireTreeScope at wiringfamily_treescope_test.go:144). D9's bound also says no tier1 verb reaches the deps constructors' seams, only lym loom drive, which is false for pusherVerbDeps and pusherDeps (pusher.go:194,207), behind the lym loom pusher verb that tier1 verbs start detached"
    fix: "In D9, either add \"a `loomCLI` wiring method the verb calls to build a seam, such as `arm`, `startPusher`, `verifySource` or `wireTreeScope`\" to the admitted entries, and extend the Bound to say a test through one proves that wiring and nothing below it, or state that D's kept steps that enter through those methods are rewritten to enter through a cobra verb or a deps constructor. Correct the Bound's \"no tier1 verb reaches the seams they build, only `lym loom drive`\" so it names the deps it holds for, the landing, seam, drift and parent-lock deps, and says the pusher deps sit behind `lym loom pusher`."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D8
    summary: "D8's list of the git reads internal/loomcli makes itself is wrong in its specifics. loomcli's non-test code calls no HasCommit and no Reflog. brokerrun.go:166,214 calls gitexec.StopReflogs, which stops reflog writes and reads nothing. ResolveSHA is a go-git read (gitrepo/merge.go:308). CommitsNotIn is reached only through fabricengine's HeadHoldsCommitsNotIn, which Scope puts out. loomcli's own process-bound read is gitrepo.Repo.IsAncestor alone (landingdeps.go:436,1119,1132). The Open risk on aim 2 rests on this list"
    fix: "In D8, replace the sentence that begins \"The git reads `internal/loomcli` makes itself are\" and the clause \"and `cmd/lym/gitrepoboundary_test.go` pins all four\" with this text. `internal/loomcli`'s own git-process read is `gitrepo.Repo.IsAncestor` (`internal/loomcli/landingdeps.go:436`, `:1119`, `:1132`), which `cmd/lym/gitrepoboundary_test.go` pins as run-bound. Its `CommitsNotIn` walks go through `fabricengine`'s `HeadHoldsCommitsNotIn` (`aheadwiring.go:277`, `landingdeps.go:579`, `pawlwiring.go:217`), which Scope puts out. Its other reads (`ResolveSHA`, `RefSHA`, `HeadRef`, `CurrentBranch`, `CurrentSHA`, `UpstreamSHA`, `Upstream`) are go-git. Update the aim-2 bullet of Open risks to cite the corrected D8."
  - id: F10
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md#Open risks
    summary: "Aim 2 of the board entry asks for reads of refs, HEAD, branches, worktrees and config to move in process. D8 moves none, because loomcli's own reads are go-git already or IsAncestor, which the boundary rule keeps in git. The reads that still run git sit in fabricengine and landingshed beneath the verbs, which Scope puts out. Only the parent can say whether that answers the aim or whether those engines' reads belong to this task"
    fix: "For the run's parent: choose to accept D8 as the answer to aim 2, with the engines' reads left out of this task's scope, or to name the reads beneath the verbs that this task must move in process (for example fabricengine's worktree and config listings). The record keeps its aim-2 Open risks line until that answer comes as an added entry."
  - id: F11
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md#Open risks
    summary: "run-machinery-core (Ready, queue 11) changes internal/loomcli/wiring.go, wiring the Bouncer predicates at wiring.go:941 per its body. autonomy-two-levels depends on it. Tasks D and F move rules out of wiring.go and the other files those tasks change, and lower the files' ratchet entries, so whichever lands second meets a moved rule and an entry that refuses growth. Only the parent can order work across runs"
    fix: "For the run's parent: choose whether D and F (and E, which shares `cmd/lym/filelength_test.go` per F2) depend on `run-machinery-core` and `autonomy-two-levels`, or run first and leave those two tasks to rebase onto the moved rules. The answer sets D1's `depends_on` column."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 folds every family-named registration into the hub shapes, including the tier2 registrations in the tier2 test files: verbsDriverBootstrapRegistration at integration_driverbootstrap_test.go:46, verbsDriverStrandRegistration at smoke_driverstrand_test.go:121 and flowHubRegistration at smoke_test.go:81. D7 and its criterion say the four tier2 tests stay as they are"
    fix: "In D7 and its acceptance criterion, replace \"The four tier2 tests stay as they are\" and \"the four tier2 tests are unchanged\" with \"F leaves the four tier2 tests' steps unchanged; A's template fold may change their registrations\"."
---

### [BLOCKING] D3 moves the goto guards into loomcore against the leaf-package rule, and the move cuts no git call

**Location:** `_lym/discussion/decision-record.md` D3

**Issue:** D3 moves the refusals of `finalizeguard.go` and `settledguard.go` into `internal/loomcore`. The record's own Constraint and PATTERN-leaf-packages hold that package to the standard library and no I/O, so the guards cannot go there as written:

- `finalizeDirtGuard` returns a `shedengine.GotoGuard`, calls `logger.Warn` on a read error and admits the move, and takes its refusal text from `landingshed.DirtyParentRefusal`. That text is a landingshed rule, which the auto-mode assumption keeps in landingshed.
- `settledSegmentGuard` reads the settle record through `shedadapters.SettleLive`, and only for a target in a review segment. A function over facts read up front would read for every target, and would turn an unrelated read error into a refusal, against Scope's "keeps every verb's behaviour".

Both guards are already functions over injected seams, tested at tier0. No `finalize_queue_*` test reaches them: only their own tier0 tests and F's `aheadawait_integration_test.go:285` call them. So the move serves neither the goal nor D3's queue-family purpose.

### [BLOCKING] Tasks D and E share `cmd/lym/filelength_test.go`, and B's guard callers reach F's and D's files

**Location:** `_lym/discussion/decision-record.md` D1

**Issue:** D1's claim that B to F share no file fails in two ways:

- `fileLengthFailures` (`cmd/lym/filelength_test.go:72-86`) refuses an entry that is above its file's line count, so a task that shrinks a ratcheted file must lower its entry. D lowers `wiring.go` and `landingdeps.go`, and E lowers `decision.go`. Those entries sit on adjacent lines 41-43 of one map, so parallel D and E edit the same hunk.
- D3's "callers of the two guards" include `aheadawait_integration_test.go:285`, which is F's, and `settledguard.go:25`, which composes `aheadCheckGotoGuard` from D's `aheadwiring.go:213`.

### [MEDIUM] Family bar patterns select tests in files no task owns

**Location:** `_lym/discussion/decision-record.md` D6, D7 and their acceptance criteria

**Issue:** The records bar's pattern selects tests in `arrasrecord_integration_test.go:81`, `bootstrapheal_integration_test.go:23`, `stencilpins_integration_test.go:27` and `sharedbootstrap_test.go:59`, and E's Files name none of them. The pusher bar's pattern selects `TestPusherDeps` (`pusher_test.go:58`) and `TestWaitForFixtureProcessesToExit_…` (`fixtureprocesses_integration_linux_test.go:24`), and F's Files name neither. A task can miss its bar on tests it may not change. The method of listing files apart from the bar's pattern produced this, so it is filed once.

### [MEDIUM] D6 moves rules that are already in loomcore and trims tier0 files for git calls

**Location:** `_lym/discussion/decision-record.md` D6

**Issue:** `subjects.go:55` and `:91` already call `loomcore.ClassifySubjectPath` and `loomcore.PlanSubjectFiles`. `decisionreplace_test.go` and `recordhistory_test.go` require only tier 0 (`decisionreplace_test.go:77` onward, `recordhistory_test.go:38`) and use no hubforge or gitkit. Neither has a step that needs a real commit.

### [MEDIUM] D2's "cleanup every hub copy goes through" names no existing path

**Location:** `_lym/discussion/decision-record.md` D2

**Issue:** Each family file copies its hub with a direct `hubforge.CopyRegistered` or `hubforge.CopyHub` call, for example `aheadawait_integration_test.go:88`. `waitForFixtureProcessesToExit` (`smoke_helpers_test.go:440`) is registered by only a few tests, among them the tier1 `bootstrapheal`, `resumerefusal` and `hubevents` tests as well as the tier2 driver hubs. The plan writer cannot tell from the record where A hooks the cleanup.

### [MEDIUM] The stated cause of the leftover pusher contradicts the code

**Location:** `_lym/discussion/decision-record.md` Constraints and D2's rationale

**Issue:** The record says the whole package passes because its longer run gives the pusher time to exit. The cleanup's doc (`smoke_helpers_test.go:428-436`) says a verb's pusher outlives any patience. `afterRun` (`internal/testkit/tmuxkit/tmuxkit.go:191-198`) kills and fails every leftover process at the package's end. The cause is unexplained, and the record states a guess as the reason D2 is needed.

### [MEDIUM] D2's wider cleanup can break D10's tier1 sleep bar of 0

**Location:** `_lym/discussion/decision-record.md` D10

**Issue:** The cleanup polls with `time.Sleep(fixtureProcessPoll)` (`smoke_helpers_test.go:413`, `:448`). costkit counts goroutine time in `time.Sleep`, and a timer inside a select goes uncounted (`internal/testkit/costkit/costkit.go:13-14`). Once every hub copy registers the cleanup, tier1's sampled sleep can rise above the 0 that D10 sets, and the record gives no bound.

### [MEDIUM] D9's entry set excludes the methods D5's kept steps enter through, and its bound is false for the pusher deps

**Location:** `_lym/discussion/decision-record.md` D9

**Issue:** The kept wiring steps call `c.startPusher()`, `c.arm(…)`, `c.verifySource()` and `c.wireTreeScope(…)`, which are none of D9's three entries. `pusherVerbDeps` and `pusherDeps` sit behind `lym loom pusher`, which tier1 verbs start detached, as the leftover pusher in Constraints shows.

### [MEDIUM] D8's list of loomcli's own git reads is wrong

**Location:** `_lym/discussion/decision-record.md` D8

**Issue:** loomcli's non-test code calls no `HasCommit` and no `Reflog`. `gitexec.StopReflogs` (`brokerrun.go:166`) stops reflog writes and reads nothing. `ResolveSHA` reads through go-git (`internal/gitrepo/merge.go:308`). `CommitsNotIn` is reached only through fabricengine. The conclusion holds, since the one process-bound read loomcli makes itself is `IsAncestor`, but the evidence for the aim-2 Open risk is misstated.

### [MEDIUM] Aim 2 moves no read: does that answer the entry?

**Location:** `_lym/discussion/decision-record.md` Open risks

**Issue:** The board entry's aim 2 asks for reads of refs, HEAD, branches, worktrees and config to move in process. The reads that still run git lie beneath the verbs in fabricengine and landingshed, which Scope puts out. Only the parent can say whether this answers the aim.

### [MEDIUM] Ordering against run-machinery-core and autonomy-two-levels

**Location:** `_lym/discussion/decision-record.md` Open risks

**Issue:** `run-machinery-core`'s body wires Bouncer predicates at `internal/loomcli/wiring.go:941`, and `autonomy-two-levels` depends on it. Both are Ready on the board. D and F move rules out of those files and lower their ratchet entries. Only the parent can order work across runs.

### [LOW] D2's fold reaches the tier2 test files D7 calls unchanged

**Location:** `_lym/discussion/decision-record.md` D2

**Issue:** The tier2 tests' registrations live in their own files (`integration_driverbootstrap_test.go:46`, `smoke_driverstrand_test.go:121`, `smoke_test.go:81`). A edits them when it folds the registrations, while D7's criterion says those tests are unchanged.

## Rejected

- The pusher bar of at most 723 equals today's measured figure (walkthrough 6, interactions 4). An unchanged bar holds F to no rise, which is coherent with D7 keeping the pusher tests' real-push steps. Its file-ownership half is kept in F3.
- The interactions lens counted `cli.go` and `parkedrun_integration_test.go:48` as further guard callers. They set or wire `parentCodeDirt` and fall away with F1, so no separate finding.

## Focus departures

- Focus: "D3, D4 and D9, dropped coverage: for the steps and subtests marked to go, settle how an implementer knows that an engine or core row holds the same behaviour, including wiring between loomcli and the engine that only the dropped step reaches." Verdict: not a defect. D3 and D4 require a tier0 row in `internal/landingshed` or `internal/runpusher` before any step it alone asserts goes. The kept flows (four queue flows, two parent-push flows, the real-merge local landing) go through `landingshed.NewFinalize` and the landing deps, so the loomcli-to-engine wiring stays reached. I did not trace each dropped subtest one by one. That enumeration belongs to Plan-Write under the rubric.
- Focus: "D3, D6 and D7 acceptance criteria and tier0 row requests: compare each requested test with the test-economy rule." D3's request for rows "for each refusal" falls with F1. The rows D6 and D7 ask for are those of the rules that move: each moved rule's existing tier0 test moves with it into one table in loomcore. The test-economy rule admits that, because it keeps one test per behaviour, so no finding.
