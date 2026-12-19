# Decision record — test-cut-cli-misc

## Goal

Cut the tests of `cmd/lym`, `internal/driftengine`, `lymnet/farmserve`, `internal/orchengine`, `internal/orchcli` and `internal/beamcli`
to table tests of pure rules and a few broad flows, following the fabric engine's cut (commits `836cd4121`, `762fdbfba`, `42172d7c2`, `1031baff2`, `de651725f`).
Each package keeps every rule tested, in a table row or a kept flow, and loses the narrow tests those cover,
the tests that re-check a lower package's rule, and the tests that pin wording or one past finding.

## Scope

In:

- The six packages' test files, test helpers and test fixtures.
- Production code of the six packages only where a rule moves into a pure function (D2), with no change of behaviour.
- The `cmd/lym` guard lists and the text D8 names.

Out:

- `internal/driftcli`, `internal/orchroute`, `internal/beamsetting`, `lymnet/farmcore` and the `lymnet/testkit` kits: outside the entry's touch path.
- Replacing a standing stand-in with the real module or a recording.
- Any change of what a verb, a guard, a watcher, a farm server or the dobby does.

## Decisions

### D1 — Each package is cut on its own, and `cmd/lym` only folds

Each of the six packages is cut by D2 to D5, judged on its own rules.
`cmd/lym` takes no rule move: most of its tests are the repository's guards, each the test of a PATTERN entry over the whole tree, and its production code is the root wiring.
Its cut is the fold of D6.
Rationale: the entry allows a package that needs only a fold, and a guard's rule already lives in one function over the tree.

### D2 — A rule a test proves through a real hub, process or loop moves into a pure function of its own package

A decision a test reaches today only through a real hub, a spawned process, git or a watcher loop moves into an unexported pure function in the same package, with one `tier0` table.
The function takes a fact struct the package declares, which the caller fills from what it read, and returns a decision value of the package's own type;
the caller keeps its reads and effects and acts on that value.
A row builds the package's own fact struct, never another module's output.
A moved rule goes into a new production file of its package.
The families that move:

- `internal/driftengine`: the capture meta directory's placement and backup numbering, and the resolution of a configured relative directory, out of the capture and compare paths.
- `lymnet/farmserve`:
  - the lease and update choice: which caller is refused or closed for another build, a pending update, a draining farm, a passed retry span or the refused-build bound;
  - the provision refusals of a provision start;
  - the shared release's take or refuse choice, verified and newer;
  - the handoff's exit code;
  - the RAM root's grant, trim-first or busy choice over free space;
  - the probe's failure and exit-code mapping over what it read;
  - the own-user mode's check of the machine's needs.
  Each stays in `lymnet/farmserve`, not `lymnet/farmcore`, since farmcore holds the hub side's decisions.
- `internal/orchengine`: the watcher's trigger choice over a reading, the config and the state (threshold, soft or hard, idle grace, stale reread, soft defer);
  the compaction phase step over a state and an event (timeouts, turn-end defers, restarts, cycle requests);
  the restart resend choice over the recorded phase;
  and the usage-limit choice over the reading, its reset time and the save result.
- `internal/orchcli`: the start refusal over the worktree's geometry (not prime or beam, foreign owner, anchor change), the under-own-hold rule,
  the launch arguments a config gives, the reconcile and push notifier choices, the parent orch strand choice, the halt's autonomy carry,
  the remote-control strand name and the runs window title.
- `internal/beamcli`: the dobby intake's triage coverage and filed-by-run-in-flight reading, the landing seams' held slugs, parent-unmerged and push-beam refusals,
  the owner-archive skip while an adopt covers the worktree, the leftover pair's landed, cancelled or halted class,
  the hub stop's split of beams from task pairs, the root-hold reading of a beam with no owner, and the dobby status rows.

A rule the exploration found pure already, such as `internal/driftengine`'s diff, expectation and verdict rules or `lymnet/farmserve`'s trim choice, does not move; only its tests fold.
A moved rule's table is a new top-level test only where no test of the package already tests that rule; otherwise its rows join that test.
Bound: a moved function holds no wait, sleep, lock or spawn, and assigns no deps field, so every wait loop stays in the file `cmd/lym/daemonwakeups_test.go` lists for it.
Rationale: the fabric method; a table row is the cheapest home for a rule, and production changes only where a rule has no other home.

### D3 — One shared rig per package

- `internal/driftengine`: one rig file holds the tree writers and readers the test files each declare, and the per-verb fixtures over `internal/driftengine/commitstore_test.go`'s store.
- `lymnet/farmserve`: `lymnet/farmserve/starthost_test.go` becomes the rig; it takes the connect-and-lease helpers, the run-lease helpers and the polling helpers the test files each declare, one of each.
- `internal/orchengine`: the watcher environment of `internal/orchengine/watcher_test.go` and `internal/orchengine/fakecreel_test.go` are the rig; the narrower environments fold into it as options.
- `internal/orchcli`: one `tier1` rig over `internal/hubforge` for the kept flows of D4, and one `tier0` harness that folds the start harness and the verb runner.
- `internal/beamcli`: one `tier1` rig over `internal/hubforge` that takes the hub, creel daemon, prime orch and mail helpers the `tier1` files each declare;
  the `tier0` fake worlds stay per verb.

A `tier0` rig and a `tier1` rig are separate support files, so each test file still names one tier.
Bound: a rig folds the standing fakes and adds no new kind of stand-in.
In `lymnet/farmserve` a farm server still starts only through `lymnet/testkit/farmstart`.
Rationale: the exploration found the same setup declared in several files of each package.

### D4 — A few broad flows per package drive its public surface

- `internal/driftengine`, `tier0`: `TestDriftVerify` becomes a table whose rows are the verify cases its subtests hold, the near-twins merged into one row each;
  each producer's existing test (baseline, await, expect, judge) becomes its flow over the rig, so no new top-level test is added for a producer.
  `tier1`: one capture flow and one compare flow, each covering success, failure, a timeout's tree kill, a held lock and a held slot; the two files' repeated cases become rows of these.
  A held-lock or held-slot row asserts drift's own outcome, its wait or its refusal, and never the lock's or the slot pool's semantics.
- `lymnet/farmserve`, `tier0`: one serve flow over a pipe dial covering admission, lease, refusal and update, folding the uncited overlapping callers of `lymnet/farmserve/serve_test.go`, `lymnet/farmserve/connection_test.go` and `lymnet/farmserve/update_test.go`.
  The tests of those files a `pattern/` background names stay beside it under their names, each trimmed to the rule its background cites.
  `tier1`: one run-session flow over a spawned server and its listener socket, folding `lymnet/farmserve/runsession_integration_linux_test.go` and `lymnet/farmserve/listenersocket_integration_linux_test.go`.
  The sshd, namespace, own-user, RAM root, tree store, npm lock, handoff and shared-release tests stay, each trimmed to one case of its substrate effect through the real mode;
  the decision cases they hold today become rows of D2's tables.
- `internal/orchengine`, `tier0`: a cycle flow (reading over threshold, handoff, compaction, resume) and a restart flow over the rig, beside the tables of D2.
- `internal/orchcli`, `tier1`: a beam up and down flow in a beam worktree, the dobby's end, and the push notifier through a creel daemon.
  `tier0`: a start flow over the harness covering a fresh start, a resume and a refusal.
- `internal/beamcli`, `tier1`: one CLI flow that reaches each verb's own refusal through a real hub, folding the refusal files `internal/beamcli/create_integration_test.go`, `internal/beamcli/land_integration_test.go`, `internal/beamcli/start_integration_test.go` and `internal/beamcli/dobby_integration_test.go`;
  a dobby tick flow over the rig (pushers, relay, reminders, Slack post, run settings read once);
  a landing deps flow folding `internal/beamcli/deps_integration_test.go` and the landing-seam test of `internal/beamcli/dobbydeps_integration_test.go`;
  and a teardown flow for leftover pairs and owner archives.

A flow asserts outcomes the package exports or records, never an unexported field.
Rationale: one flow per shape of use proves the wiring the rows of D2 leave out.

### D5 — What the cut deletes and keeps

Deleted:

- A narrow test whose rule a row of D2 or a flow of D4 covers: the kept row or flow asserts the same outcome over a case that reaches the same branch;
  otherwise the case becomes a row of the kept test.
- An assertion that re-checks a lower package's own answer, such as `lymnet/farmcore`'s admission, `internal/runproc`'s roles, `internal/orchroute`'s lookups,
  `internal/beamsetting`'s settings or the lock and gate-slot semantics; the package's decision over that answer stays tested.
  `internal/orchcli`'s re-checks of `internal/orchengine`'s config, cycle-mode, resume-context and start-choice rules go too.
- A test that pins the static wording of a notice, prompt or message, such as the stencil wording of `internal/orchengine/prompt_test.go`;
  an assertion on a value Go fills or a fragment Go chooses moves to a row or flow.
- A test that exists for one past finding, unless its case broke before and no kept test catches its break, in which case it becomes a row.
- Every helper, export-for-test and fixture nothing reads after the cut.

Kept:

- Each test of the six packages that a `pattern/` background, `PATTERN.md`, a `contracts/` file or a `doc.go` names, under its name, in its package; the tests folded into it become its rows.
  A name matches only a citation of the same package: `pattern/PATTERN-run-fsm.md`'s `TestRun` is `internal/runpusher`'s, so `lymnet/farmserve`'s `TestRun` is judged like any other test.
- The enforcement test `internal/orchengine/seam_enforcement_test.go`.
- The `tier3` tests: `lymnet/farmserve/units_contract_test.go`, `internal/orchcli/smoke_cycle_test.go` and `internal/orchcli/smoke_live_test.go`.
- A case that guards something critical keeps a row even when it did not break before.

A test carrying `//testtiming:keep` is judged like any other; its marker goes with it.
Rationale: the entry's method and the test-economy rule.

### D6 — `cmd/lym`'s guards stay, and only its wiring and failure-text tests fold

- Every `//lym:guard` test stays, under its name and with its markers, with its allowlists, ratchet entries and file lists, bar D8's edits.
- The scanner support files, `cmd/lym/gitkitspawn_test.go`, `cmd/lym/tmuxkitspawn_test.go`, `cmd/lym/tiersleep_test.go` and `cmd/lym/treesitterlink_test.go`,
  keep their sets, allowlists and chain search where they are, since `pattern/PATTERN-test-speed.md` and the guards' failure texts name those files;
  each scanner keeps its one self-test.
- A guard's failure-message test, such as `TestFileLength_FailuresNameTheFix`, becomes a row of its guard's self-test when it asserts a value Go fills, and goes when it pins wording.
- The root wiring tests of `cmd/lym/main_test.go`, `cmd/lym/exitcode_test.go`, `cmd/lym/jsonhelp_test.go`, `cmd/lym/shortcuts_test.go`, `cmd/lym/prerunlogging_test.go`, `cmd/lym/prerunseams_test.go`
  and `TestCLITree_EveryCommand` fold into one unmarked `tier0` table over the command tree, beside `cmd/lym/main_integration_test.go`'s dispatch flow.
  `TestCLIForm_EveryCommand` stays apart with its `//lym:only` marker, and a test carrying a `//lym:` marker folds only into a test carrying the same markers,
  so each case runs under the same gate keys as before.
- The stand-in contract tests of `pattern/PATTERN-network-module.md` and `pattern/PATTERN-test-stand-ins.md` stay as they are.

Bound: no guard loses a check, so a break each guard caught at the merge base still fails it.
Rationale: a guard is the test of its PATTERN entry; folding the wiring and failure-text tests is the cut that is left.

### D7 — The change description states each package's figures before and after

For each package the change description gives, before and after:
the test lines (`wc -l` over the package's `*_test.go`), the count of top-level test functions other than `TestMain`,
and the `tier1` git calls and processes in the `latest` entry of the package's `tier: 1` row of `lym gate report --slug test-cut-cli-misc`'s `package_costs`.
The before costs are read right after a whole-package `tier1` gate call over the six packages, run with `--no-carry` before the run's first change to them; the after costs right after the run's last such call.
Each call's test counts in the report's `calls` show that the tier ran each package.
The lines and counts before are those at the merge base.
Two packages have no `tier1` cost, and the description says so instead of a figure:
`internal/orchengine` holds no `tier1` test, so the call starts no binary of it;
and `lymnet/farmserve`'s test binary prints no cost line, since the network module's test main measures none.
Rationale: the entry's done-when; `PATTERN-test-speed` states a cheaper-test aim in its counts, never in seconds.

### D8 — Text and guard lists follow the cut

- A comment, `doc.go` paragraph or `pattern/*.md` background that names a test, helper or fixture the cut removes is updated to name what replaced it, or drops the name.
  A background's edit changes no PATTERN entry line.
- A production file a rule move shrinks has its entry in `cmd/lym/filelength_test.go` lowered to its new length, or removed once it is within the 1000-line cap.
- A production file `cmd/lym/daemonwakeups_test.go` lists keeps its name, or the list follows its rename.
- A guard's allowlist entry keyed on a test file of the six packages that the cut moves, merges or deletes follows it, so the entry stays true.
- `docs/benchmarks/test-redundancy.md` and the reports under `docs/research/` are measurement reports and stay as they are.

Rationale: a name left pointing at a deleted test or file misleads the next reader, and a stale ratchet entry fails the length guard.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

## Constraints

- Discussion-time snapshot at base `ffbdc9460`, 2026-12-19, for scale; D7's measurements are the figures the change states:

  | Package | Test lines | Top-level tests, `TestMain` included |
  |---|---|---|
  | `cmd/lym` | 11782 | 113 |
  | `internal/driftengine` | 11144 | 49 |
  | `lymnet/farmserve` | 10334 | 95 |
  | `internal/orchengine` | 8102 | 143 |
  | `internal/orchcli` | 7502 | 81 |
  | `internal/beamcli` | 8027 | 76 |

  From `wc -l` and `grep '^func Test'` over each package's `*_test.go`.
- `PATTERN-test-speed`: every test opens with its tier's `Require` (`tiercheck.Require` in `lymnet/farmserve`); a flow sits at the lowest tier its real modules run in; no cost baseline is raised.
- `PATTERN-network-module` and `PATTERN-test-isolation`: `lymnet/farmserve`'s tests import no lym package and use the module's own kits.
- `PATTERN-test-stand-ins`: no new stand-in for a module's state; the standing fakes stay.
- `PATTERN-test-only-code`: a pure function moved by D2 is called by production; an export-for-test nothing calls after the cut goes.
- `PATTERN-file-length`: a new production file stays within 1000 lines; a ratchet-listed file does not grow.

## Auto-mode assumptions

- D1, D2, D6 and D7's two packages without a `tier1` cost were auto-picks; the question ledger gives each.

## Open risks

- `test-cut-shuttle`, `test-cut-dobby-batten`, `test-cut-reed` and `test-cut-loom-plan` edit `cmd/lym/filelength_test.go`, `cmd/lym/tiersleep_test.go` and `cmd/lym/cwdmutation_test.go`;
  whichever run lands second resolves merge conflicts in those files.
- `test-cut-dobby-batten` relies on `internal/beamcli/dobbydeps.go` leaving its new seam unset; D2's moves out of that file assign no deps field, and the later landing resolves any text conflict.
- `test-growth-guard`, in Darn-Write, adds a test count baseline per package over top-level tests and subtests.
  Its count is not yet defined; if it counts each table row as a subtest, a package whose narrow tests become rows may not fall, and a landing of it before this task's could fail this task's gate.
- For the parent: `lymnet/farmserve`'s `tier1` git calls, which the entry's done-when asks for, have no source, since the network module's test main measures no cost; is stating them as not measured (D7) acceptable?
- For the parent: should a test-cut note be filed for `internal/driftcli`, whose integration tests repeat engine cases and which lies outside this entry's touch path?

## Acceptance criteria

- D1: none of the six packages has more test lines or top-level tests than at the merge base, each but `cmd/lym` has fewer test lines, and every gate passes.
- D2: each family D2 names as moving ends as an unexported pure function called by the code that held it, with a `tier0` table whose rows hold the cases the deleted tests asserted, each row building the package's own fact struct.
- Review: D2 — no change of behaviour; each moved rule's diff only extracts the decision and calls it, in a new file, and no moved function waits, sleeps, locks, spawns or assigns a deps field.
- Review: D3 — each package's rig is one file set per tier, and no test file outside it declares a helper the rig holds; no new kind of stand-in appears in the diff.
- D4: the flows D4 lists exist at their tiers and pass, each asserting exported outcomes or records; `internal/driftengine` gains no top-level producer test.
- Review: D5 — for each deleted test, the change description's per-package list names the row or flow now holding its rule, or names it as a wording pin, a lower package's answer, or a past finding with no kept break.
- D5: each test of the six packages that a `pattern/`, `PATTERN.md`, `contracts/` or `doc.go` citation names at the merge base remains under its name in its package and passes.
- D6: every `//lym:guard` test of `cmd/lym` at the merge base still exists under its name with its markers and passes; `TestCLIForm_EveryCommand` keeps its `//lym:only` marker; the folded wiring table holds the cases its replaced tests asserted.
- Review: D7 — the change description holds, per package, test lines, top-level tests other than `TestMain`, and `tier1` git calls and processes before and after, measured as D7 says,
  with each measuring call's test counts from `lym gate report`'s `calls`, and with `internal/orchengine` and `lymnet/farmserve` stated as having no `tier1` cost.
- D8: `cmd/lym/filelength_test.go` and `cmd/lym/daemonwakeups_test.go` pass.
- Review: D8 — no comment, `doc.go`, `pattern/*.md` background or guard allowlist names a test, helper or fixture the diff removes.

## Notes for the plan writer

- In each package the rig card precedes its rule-move, flow and fold cards.
- D7's before costs need a whole-package `tier1` gate call with `--no-carry` before the first card that changes the six packages.
