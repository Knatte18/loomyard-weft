# Decision record — test-cut-reed

## Goal

Cut the tests of `internal/reedengine` and `internal/reedcli` to a few broad flows plus table tests of pure decisions,
by the method the fabric engine's cut used (commits `836cd4121`, `762fdbfba`, `42172d7c2`, `1031baff2`, `de651725f`).
No rule is left untested: each rule sits in a table row or a kept flow.
D8 gives the figures the cut is measured by.

## Scope

In:

- `internal/reedengine`: its tests and the production edits that pull a rule out into a pure function.
- `internal/reedcli`: the same.
- `internal/reedengine/render`: measured and reported. Its tests are left unchanged, since it has one small tier0 test file.
- The guards and docs that name a reed test file or test by name, kept true after a rename or deletion:
  `cmd/lym/tiersleep_test.go`, `cmd/lym/cwdmutation_test.go`, and the test names `internal/reedengine/doc.go` and `internal/reedcli/doc.go` cite.

Out:

- Reed tests in other packages.
  The entry touches only `internal/reedengine` and `internal/reedcli`.
- `internal/testkit/tmuxrec` and its recordings, `internal/testkit/tmuxkit` and `internal/testkit/ptykit`: they are used as they stand, not changed, and no scenario is recorded.
- Any change in reed's behaviour, its tmux call sequences included (D2).
- `docs/benchmarks/test-redundancy.md`, a dated generated report, is not regenerated.

## Decisions

### D1 — Rules stay in their own package; no reed core package

A rule is moved into a pure function in the package that holds it today, never into a new `reedcore`.
The function takes only values already read, such as parsed panes, windows, sessions, state or config, and returns the decision.
The engine or CLI keeps the reads and the tmux, file and process effects, and asks the function.

Rationale: reed's rules are already reachable at tier0 in place, as in-package `plan*`, `parse*` and `classify*` functions with tables, such as `planReconcile`, `planOwnWindowPlacement`, `planResumeLaunches` and `classifyIfAbsent`.
The entry allows either place.

### D2 — Rules reedengine still proves only through tmux get a pure function and a table

Each decision that a test now proves only through a real tmux server, or only through a `fakeTmux` script of a whole verb, is pulled into a pure function with a tier0 table test over built parsed values.
The candidates the inventory found:

- the shell-window fix and its window lookups in `internal/reedengine/windoworder.go` (`planShellWindowFix`, `highestWindow`, `findSessionWindow`);
- `pruneWindowGroups` in `internal/reedengine/ownwindow.go`, which makes no tmux call (`ownwindow.go:339-350`), so it gets a table only;
- the strand-window target choice in `internal/reedengine/windowtarget.go` (`markedStrandsWindow`, `strandWindowTarget`);
- the live, foreign or unprobeable classification inside `classifyRecordedSessionLocked` in `internal/reedengine/generation.go`;
- the argv choices `shellOptionArgvs` and `statusFormatPinArgvs` in `internal/reedengine/windowsize.go`, which are pure already and get table rows.

An extraction keeps each verb's tmux calls as they are: the same reads in the same order, and no probe added.
Each extraction's calls are pinned by a tier0 test of D5's per-verb-family set, which asserts the calls of the verb that runs the decision.
It is built only from answers today's tier0 `fakeTmux` tests already script, or the fake's default empty answer to an unscripted verb, so the Constraints' no-new-answers rule holds,
and it passes unchanged across the extraction:

- the shell-window fix and its window lookups: family 2's test, over the shell-window fix `ensureShellWindowLocked` runs;
- the strand-window target: family 2's test, over add's window-target choice.
  Its calls, `list-panes -s` and then the strands-marker `list-windows`, are reached at tier0 through the fake's derived `@0` session listing and its default empty answer (`internal/reedengine/faketmux_test.go`, `fakeStrandWindow` and the `fakeTmux` doc);
- the generation classification: family 4's tier0 test, which takes in `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` from `internal/reedengine/generation_test.go` and, before the extraction, gains an assertion of the classification's `list-sessions` and `display-message` calls in order.
  `answerGenerations` scripts those reads;
  today its answers reach the unidentifiable verdict in that test and the live one in `calleefailures_test.go` and `spawn_test.go`;
- `shellOptionArgvs`: family 2's test, over the window-geometry pinning `pinGeometryOptionsLocked` runs;
- `statusFormatPinArgvs`: family 3's test, over the bindings boot, and family 2's, over the window-geometry pinning.

A decision whose next read depends on an earlier decision, such as the generation classification, splits into staged pure functions, one per read.
A decision that is only a conjunction of flags and one read, such as `reviveDueLocked`, gets no table of its own; its family flow covers it.
The dead-holder name reclaim in `reclaimDeadNameLocked` in `internal/reedengine/strand.go`, which `AddStrand` calls, is the one exception to the first rule of D2 and is not extracted.
Its reads past the pane listing are engine liveness and pane age (`strand.go:292-297`), and no tier0 answer reaches them:
its decision rows run only at tier2, in `TestAddStrand_ReclaimsADeadHoldersName` (`internal/reedengine/strand_integration_test.go:248`).
An extraction would have no sequence pin without new scripted answers, which the Constraints refuse, so D5's family 1 holds the rule as a kept flow.
Plan maps the full set: every decision a deleted test proved gets a row or a kept flow (D7).

Rationale: this is the fabric method's first step (`836cd4121`), and it is what lets D5 delete the per-file real-tmux twins.
Keeping the call sequences also keeps every `tmuxrec` replay that reaches reed, in its own and other packages, answering.
Those replays reach the session start, stop, paste, status and pane-listing path.
On it the recordings also hold the shell-window fix's `rename-window`, the strands-marker `list-windows` and the geometry and status-format pins,
and a replay refuses any call its recording lacks (`internal/testkit/tmuxrec/tmuxrec.go:399-421`), so they pin those calls on that path; the tests named above pin the rest.

### D3 — Rules reedcli proves through a hub or tmux get a pure function and a table

The decisions get pure functions with tier0 tables:

- the window placement mode, inherit, prime or a named place, that `windowPlacementMode` and `modeFrom` in `internal/reedcli/placewindowchild.go` choose;
- the worktree and title choice of `windowWorktree` and `terminalWindowTitle` in `internal/reedcli/window.go`: no worktree, no hub, prime or task, and the title fallbacks;
- the retile window mode of `retileWindowMode` in `internal/reedcli/retile.go`.

Each pure function takes the read chain, machine mode and names as values.
`tentedRefusal`, `tentedRemoveRefusal` and the `tentedRefusedVerbs` map in `internal/reedcli/tented.go` are pure already and have no reedcli test.
They get one table that asserts refused or allowed per verb and flag set.
No sentinel is added for it.
The follow and switch flag validators join the existing validator table instead of keeping a `cli_test.go` row each.

Rationale: these choices are what pin reedcli's tier1 window tests to a real hub, which costs most of its tier1 git calls (D8).
Once each is a table row, one tier1 flow (D6) proves the wiring.

### D4 — One shared rig per package

- reedengine: `internal/reedengine/realtmux_helper_test.go` becomes the one rig for every tier2 flow.
  It takes in the helpers other files host today: `seedReedConfig`, `waitUntil` and `windowOfPane` from `internal/reedengine/contract_integration_test.go`, and the pty harness of `internal/reedengine/attachgeometry_integration_test.go`.
  The rig holds no test function and names no tier.
  The tier0 tests keep `newTestEngine` and the `fakeTmux` of `internal/reedengine/faketmux_test.go`.
- reedcli: the helpers of `internal/reedcli/smoke_test.go` become the one rig, in a support file with no test function.
  It holds two starts, kept apart:
  - a hub start, `hubforge.CopyHub` alone, which the tier1 window flow takes;
  - a hub-and-server start, the hub start and then `tmuxkit.KillOnCleanup` on the hub's server key before the first reed boot, which only tier2 flows call.
  The per-file rigs with one owner fold into it or go with their tests: `listingLog`, `listerEnv`, `runVerb`, `statusNames`, `listRows`, and `eventually` and `settled` from `internal/reedcli/placewindowchild_integration_test.go`.
  `fakeStrandOps` folds into the rig and is not deleted, since the kept `TestRemoveDetach` (D6) and the down verb's tier0 test use it.
- Server sharing, in either package:
  - A subtest takes `tmuxkit.PackageServer`, or a hub server its flow shares, only when it names its own sessions, kills no server, and asserts nothing about the server's whole session set or client set.
  - Key bindings live in server-wide key tables, a server option (`-s`) is one value for the whole server, and a global option (`-g`) is the value every session of the server takes unless it sets its own.
    Pinned by tmux(1), as installed on this host: KEY BINDINGS says keys are bound in a key table,
    and OPTIONS says the server has a set of global server options which do not apply to any particular window or session or pane,
    and that sessions which do not have a particular option configured inherit the value from the global session options.
    Reed's own boot writes such state the same way for every session of one config: it binds its `-n` keys and sets `remain-on-exit`, `mouse`, `destroy-unattached`, the status-format, bar and bindings options with `-g`, and `exit-unattached` and the `tmux.conf` claim with `-s`.
    The sites: `bind-key -n` and the bindings options in `internal/reedengine/bindings.go`;
    `set-option -g remain-on-exit` and `-g mouse` in `internal/reedengine/lifecycle.go`;
    the status-format pins in `internal/reedengine/windowsize.go`;
    the bar options in `internal/reedengine/barstate.go`;
    `-g destroy-unattached`, `-s exit-unattached` and the `-s` `tmux.conf` claim in `internal/reedengine/tmuxconf.go`.
    The subtests on one shared server boot reed with one config.
    A subtest that sets a global or server option, a key binding, a hook or a sourced config file to a value of its own, such as a mouse setting, a `reed.tmux_conf` or a pinned server config, or that asserts such a value, takes its own key.
  - A subtest that asserts one session's whole pane set, or needs a session with no strand tracked, boots its own worktree, so its session is its own.
  - A subtest that attaches a client or reads every client on the server takes its own key.
  - A subtest that runs `down`, `kill-server` or teardown takes its own hub and key.
  - A subtest that asserts on reed's own server start, its debug logs or its recovery after a kill registers its key after reed's first boot, per `PATTERN-test-isolation`'s hermetic servers section.

Rationale: this matches `762fdbfba`'s one rig per package.
Sharing a server across subtests is what cuts the tier2 `tmux_servers` count.
The exceptions keep each subtest proving what it proved before.

### D5 — reedengine's broad flows

The tier2 tests become one broad test per family, each with named subtests over the rig:

1. Strand lifecycle: up, add including if-absent and name reclaim, paste-submit, remove including the sole strand, down, and revival or resume after a server rebirth.
   The sole-strand removal now in `contract_integration_test.go`, `TestRemoveStrand_SoleStrandEmptiesSessionSucceeds`, becomes a subtest here.
   It pins no last-pane fate `doc.go` lists: Selvage keeps the session alive, so the empty-session branch is never reached.
   The subtest gains a step that adds a strand after the removal and asserts that strand live after a reconciling verb.
   `TestAddStrand_ReclaimsADeadHoldersName` folds in as a subtest and holds the dead-holder name reclaim rule as a kept flow (D2).
2. Windows and layout: own window, window order, Selvage pane and its healing, follow, window target and shared-window resize.
3. The attached client, through ptykit: attach, bar, bindings, button click, remote-control marks, activity, and the mouse and tmux.conf boot.
4. The server: server config pins, `reed.tmux_conf`, log prune, stop server, down's force kill of hangup-immune children, generation, and the panes listing and its reconcile.

A family test calls `t.Parallel` and runs its subtests in parallel.
The subtests that set process-global state, such as `t.Setenv("HOME", …)` in today's server-config and ensure-session tests, go into one serial test of their family, which names that state in a comment.
The tier0 per-verb-family test runs serially too when it takes in a test that captures the process-wide logger, such as `TestEnsureShellWindow`.

Each test of `internal/reedengine/contract_integration_test.go` that pins a wire behaviour listed under `internal/reedengine/doc.go`'s multiplexer contract stays a test of its own.
These include `TestMultiplexerContract`, `TestExactSessionTargetsNeverPrefixMatchSiblings`, `TestSessionNameRewriteIsSilentAndExactTargetsMissIt` and `TestDisplayMessageDoesNotErrorForAnAbsentSession`.
Its other tests fold into the families above.

Each per-file `_RealTmux` twin either folds into its family as a subtest that proves an effect, or is deleted where a D2 table row decides the same thing.
A tier2 test whose behaviour is on no family's list goes into the family whose verb it drives:
the strand verbs, such as spawn, launch script, name repair, end session, switch, strand ops and pane memory, go to family 1,
the session reap goes to family 2, and the Slack toggle's server-boot test goes to family 4.
Otherwise it is deleted under D7 when a D2 table row decides the same thing.
The tier0 `fakeTmux` tests that re-check a pure rule a table already holds are deleted.
Those that pin a tmux call sequence fold into one tier0 test per verb family, such as paste-submit's single invocation.
That test asserts, in order, the tmux calls of every verb whose decision D2 extracts, apart from `pruneWindowGroups`, which makes no tmux call and gets a table only.
Plan may merge two families into one test, but never splits a family back into per-file tests.

### D6 — reedcli's broad flows

- tier2:
  1. CLI lifecycle, kept in `internal/reedcli/cli_integration_test.go`, the path `cmd/lym/cwdmutation_test.go` and a comment in `internal/webstercli/cli_tmux_test.go` cite.
     It covers cold hub refusals, state file, up, add including the `--if-absent` reopen and a strand pane spawned at its told anchor, naming and list, status, `--unless-name`, attach,
     remove detached, from inside a strand included, and foreground, the retiring field of status, debug-log prune, Selvage keep-alive,
     a foreign pane that up reaps and add never adopts, its pid polled gone, the refusal of a worktree name tmux would rewrite, down and teardown,
     with down in one worktree leaving a sibling's session, pane subtree and backing server alive, on a hub of its own (D4).
     The refusal subtest boots a sibling worktree under such a name and reads the socket's session list for two names only:
     no session under the rewritten name, and the prime worktree's session still there.
     It replaces `TestCommand_ColdHub`, `TestStrandNamingAndList`, `TestSmokeColdStart`, `TestSmokeAttach`, `TestSmokeDebugLog`, `TestSmokeSelvage`, `TestSmokeTeardown` and `TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite`,
     and the subtests `ForeignPaneIsReapedByUpAndNeverAdoptedByAdd`, `IfAbsentReopenIsIdempotent`, `StrandPaneSpawnsAtToldAnchorNotProcessCwd` and `RemoveByNameDetachedFromInsideStrand` of `TestSmokeSessionReconcile`.
     The foreign-pane subtest boots its own worktree (D4), since it asserts the session's whole pane set and needs no strand tracked.
     Its pid check stays here because no reedengine test asserts the pid:
     `TestLaunchStrandLocked_ReapsUntrackedPanesBeforeChoosingASplitTarget` asserts the kill-pane call and the pane's absence, and `TestNewReapPolicy_ThreeQuestionsAssertedIndependently` is a policy table.
     Every subtest in `cli_integration_test.go` drives reed through `clihelp.ExecuteIn` with the worktree as its argument, and calls neither `t.Chdir` nor a helper that changes the working directory.
     The rig's hub release helper takes the worktree path and never calls `os.Chdir`.
  2. Recovery, in a file apart from `cli_integration_test.go`:
     - a stale state file whose strand the CLI restores;
     - an orphan session whose remove never kills a sibling's panes,
       whose refused resume leaves no second session, whose down names the session it abandons without killing it,
       and whose named remedy clears the refusal, each a step of that subtest, on a hub and key of its own (D4), after which `TestSmokeOrphanSession` is deleted;
     - up after `reed.json` is removed while the session is up rebuilds Selvage under a new pane id, keeps the record-bound strand panes alive, and the next add succeeds,
       taken from the subtest `UpSurvivesAScrubbedStateFileWhileTheSessionIsUp`, on a worktree of its own (D4), after which `TestSmokeSessionReconcile` is deleted;
     - resume after the server is killed: the up after the kill clears the strand's stale binding, and resume rebuilds the strand live.
       This is `TestSmokeCrashRecovery`'s claim, and that test needs no LLM: it holds no `llmkit` call, and only its tier gate puts it at tier3.
       The subtest registers the hub key after reed's first up, per D4, and drives reed through `clihelp.ExecuteIn` in place of `t.Chdir`.
       Its strand runs `smokeReapLaunchCmd`, which picks the launch line per OS, in place of the hard-coded `pwsh` line.
       `TestSmokeCrashRecovery` is then deleted.
  3. Watchdog: daemon start, discover signal, reap by exact name with the in-flight mark cleared, and its exits.
     It replaces `TestWatchdogDaemon` and `TestWatchdogReap`.
- tier1: one window flow over a hub that drives the window, placement, retile, enter-session, end-pair-processes and OOM-notice mailbox verbs end to end.
  It replaces the window, placement, title, hand-terminal, enter-session, end-pair-processes and OOM integration files.
- tier0: the existing tables and the scripted flows `TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal` and `TestWatchdogCmd_ExitsZeroBeforeOrInsteadOfLooping` stay, trimmed where a row repeats another.
  `TestRemoveDetach` stays among them, with the `fakeStrandOps` fixture it needs:
  its rows pin the order reedcli's remove verb runs over its own `spawnRemove` seam, marking the strand retiring, spawning, clearing the mark when the spawn fails and naming a failed clear.
- tier3: `TestSmokeClaudeResumeRecallsCodeword` stays, since only a live session shows a transcript that stops persisting.

A reedcli flow test calls `t.Parallel` and runs its subtests in parallel.
The subtests that set process-global state go into one serial test of their flow, which names that state in a comment:
`t.Setenv` of `agentname.StrandNameEnv` (`oomnotice_integration_test.go`), of `PATH` and `pauserecord.RunProcessEnv` (`placewindowchild_integration_test.go`),
and the `pauserecord.InstallGate` of `TestEndPairProcesses` (`endpairprocesses_integration_test.go`),
and the process-wide logger output and verbosity that `logcapture.Capture` and `logcapture.CaptureVerbose` repoint, with the durable log sink directory a cleanup resets through `logger.SetDurableSinkDir` (`placewindowchild_integration_test.go`).

The reedcli flows assert what the CLI wires: its envelopes, state file and the strands it leaves.
They do not re-check a reedengine rule's cases.

### D7 — What is deleted

A test is deleted when one of these holds:

- a D2 or D3 table row, or a kept flow, covers its behaviour,
  such as the rule cases of reedcli's `TestStatus_ReportsRetiringPerStrand`, whose retiring key D6's CLI lifecycle flow asserts;
- it re-checks a rule a lower package tests:
  - in reedcli, `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand`, which reedengine's sole-strand subtest covers with its add after the removal (D5).
    Its psmux run on Windows is given up, since its own comment says the behaviour is not backend-specific;
  - in either package, a test of `agentname`'s naming or `shell` quoting rules;
- it pins only error wording;
- it pins one past fault that is not critical by the test-economy rule, such as `TestSmokeSwitchDeclinesStencilSeedPass`, which asserts only an empty stderr.

Plan reads each test before deleting it.
A test carrying `//testtiming:keep` is deleted only when its replacement row or subtest asserts what the marker's reason names.

A refusal stays asserted by its error kind or sentinel, by an envelope field, or by refused-or-allowed in a table, inside a flow or table.
A past fault that is critical is kept as a subtest or row of its family, never as a test of its own.
Critical means the fault lands wrong code, loses data, or corrupts a record or run state, as the test-economy rule defines it.
This cut reads run state to include killing or corrupting another worktree's session or processes.
These are critical:

- a remove from a copied `reed.json` that kills a sibling's panes;
- up after `reed.json` is removed under a live session, which once wedged the worktree so that up and resume failed on every later call;
- a worktree name tmux would rewrite, whose refused up must leave no stray session on the shared server and keep the sibling's session;
- an unreadable worktree root read as gone (`TestWorktreeRootGoneAndHubIsLiveDir`);
- exact-name targets matching by prefix, held by the contract tests;
- a reap kill target matched by prefix;
- down leaving hangup-immune pane children alive;
- down abandoning a live recorded session, reporting ok and deleting `reed.json` while the session runs (`internal/reedcli/smoke_staterecovery_test.go`, `DownReportsTheSessionItAbandons`);
- a refused resume of an orphan session leaving a second session on the shared server (same file, `DiagnosticVerbsNameTheOrphanSessionRatherThanPointingAtResume`);
- a down in one worktree killing a sibling worktree's session, pane subtree or backing server (`internal/reedcli/smoke_teardown_test.go`, `DownInOneWorktreeLeavesSiblingSessionAlive`).

The source-scanning tests `internal/reedengine/panebin_enforcement_test.go` and `internal/reedengine/selvagepane_enforcement_test.go` pin a code shape a PATTERN rule names.
They stay.
Helpers and fixtures nothing uses after the cut are deleted, `fakeTmux` helpers included.

### D8 — Before and after figures

The change description gives, for `internal/reedengine`, `internal/reedengine/render` and `internal/reedcli`:

- test lines, from `wc -l` over the package's `_test.go` files at the merge base and at the head;
- tier1 `git_calls`, from `lym gate report`'s `package_costs` for that package and tier;
- tier2 `tmux_servers`, `git_calls` and `processes` from the same report.
  Reed's cost sits in tier2, and reedengine's tier1 git calls are already zero.

The before figures are each package's newest measured run (`latest`) in `lym gate report`'s `package_costs`, each tier's entry named by its `measured` stamp and host:

| Package | tier1 git_calls | tier1 measured, host | tier2 git_calls | tier2 tmux_servers | tier2 processes | tier2 measured, host |
|---|---|---|---|---|---|---|
| reedengine | 0 | 2026-12-19T10:23:11+01:00, neve | 0 | 43 | 144 | 2026-12-19T15:29:14+01:00, septim |
| reedengine/render | 0 | 2026-12-19T10:23:11+01:00, neve | 0 | 0 | 0 | 2026-12-19T15:29:14+01:00, septim |
| reedcli | 655 | 2026-12-19T14:25:32+01:00, septim | 782 | 25 | 1035 | 2026-12-19T15:29:14+01:00, septim |

The after figures come from one uncached run of each tier per package at the head:
`lym gate test --no-carry --tier <n> ./internal/<pkg> -- -count=1`, naming the one package.
`lym gate report` read right after gives them.
The proof that a figure is that run's: the package's `latest.measured` falls inside that run's own `tier_runs` entry on this task's row.
The after figures name that run's host; the counts do not depend on the machine.

Rationale: the entry asks for test lines and tier1 git calls, and `PATTERN-test-speed` says a cheaper-tests aim states its result in `package_costs` counts, never wall seconds.
The tier2 counts are added because tier1 alone shows no change for reedengine.
Latest against latest compares one run with one run; the baseline is a ratcheted minimum.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

### Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file

Decision: Every redundancy run of this task is go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-<task slug>.md, with tier2 added to the tags when a measured package holds tier2 tests. It replaces the integration,tmux spelling in this record's earlier entries. The file is not committed; the plan names the stderr line 'redundancy: <pkg> (<n> tests)' and the report's candidate list as the evidence.

Rationale: With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.

### Added after Discussion (parent, 2026-12-19): Reedengine's rig may span three files for the Linux-only pty harness

Decision: Choice one: reedengine's rig is realtmux_helper_test.go with realtmux_pty_linux_test.go and realtmux_pty_other_test.go; the one-rig-file criterion counts these three as the rig.

Rationale: Build constraints force the pty harness into its own files; calling the split by its name is honest, while choice two keeps the words and splits the rig anyway.

### Added after Discussion (arbiter, 2026-12-19): Reedengine's tier0 tests of no admitted kind are folded, not admitted

Decision: The acceptance criterion's list of reedengine tier0 test functions stands as written and admits no further kind. Card 11 (reedengine-redundancy-cut) step 4 deletes or folds every tier0 test that step 3 does not keep, whether or not it drives a fake, config_test.go and state_test.go tests included: each is deleted when a kept table row or flow subtest holds its rule, or moved as a subtest that keeps its assertions into the card 1 (reedengine-verb-family-call-tests) family test of its verbs, family 4 when no single family's verbs call it. A moved test carrying //testtiming:keep still asserts what its marker names.

Rationale: Plan review round 2 finding F1 offered two fixes; the round 2 fixer took the second, which keeps the criterion true without widening it, so the review segment ends at its hard cap with that fix in place.

## Constraints

- `PATTERN-test-speed` holds for every kept and new test.
  For this cut that means:
  - a flow that boots tmux is tier2, and a flow over a hub with no tmux is tier1;
  - a support file a tier1 test calls registers no tmux key (D4).
  A cheaper package needs no baseline step, since the landing lowers it, and the design expects no `lym gate baseline raise`.
- `PATTERN-test-isolation` holds for the rigs: tmux keys only from `tmuxkit`, and hub fixtures only from `hubforge` with no wrapper type.
- `PATTERN-test-stand-ins`: `fakeTmux` is a standing hand-written stand-in for tmux.
  The cut adds no new hand-scripted tmux answers to it.
  A kept tier0 test uses only answers the kept tests already script, or the extracted pure function's parsed input.
- `PATTERN-file-length`: `internal/reedengine/lifecycle.go` is on the ratchet at 1063 lines and may only shrink.
  No production file grows past 1000 lines.
- `PATTERN-test-only-code`: every extracted pure function is called from production.
- Fabric's method: a rule's narrow test is deleted only once its table row exists (`42172d7c2`).
  A rule moves only when it can be a function of read values (`836cd4121`).
- The guards that list reed test paths stay true:
  - `cmd/lym/tiersleep_test.go` exempts `internal/reedcli/barpush_test.go` by path;
  - `cmd/lym/cwdmutation_test.go` lists `internal/reedcli/cli_integration_test.go` in its subject-set entry, whose reason names the `clihelp.ExecuteIn` seam, and in a `//lym:watch` line.
  A renamed or deleted file updates or drops its entry, and the CLI lifecycle flow keeps that seam.
  Every subtest folded into `cli_integration_test.go` drives reed through `clihelp.ExecuteIn` with the worktree as its argument,
  and calls neither `t.Chdir` nor a helper that changes the working directory, since the guard reads only the file itself (D6).

## Auto-mode assumptions

- D1, D5, D6 and D8 are auto-picks; the support log's question ledger holds each one's reason.

## Open risks

None.
The questions the earlier entry left to Plan are settled in D2.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - d6-flows-no-process-global-rule (class design, severity MEDIUM, open in rounds 1, 2)
  - d7-critical-definition-departs-from-test-economy (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Plan-Review -->
- Plan-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/plan/round-2-review.md; fixer report: _lym/reviews/plan/round-2-fixer-report.md.
  - reedengine-tier0-set-not-reached (class design, severity MEDIUM, open in rounds 2)
<!-- /lym:carry-over Plan-Review -->

## Acceptance criteria

- No rule is left untested.
  Each D2 and D3 decision is a pure function, or a set of staged ones, with a tier0 table, called from production (D1, D2, D3).
  Every rule a deleted test proved has a table row or a kept flow subtest (D7).
- The tmux call sequences are unchanged (D2):
  each D2 extraction's sequence test that D2 names passes unchanged across the extraction,
  and `internal/testkit/tmuxrec`'s tier0 replay of every recorded scenario passes, as do the other packages' tests that replay through it, for the session start, stop, paste, status and pane-listing path its scenarios reach.
- reedengine's tier2 tests are the D5 family flows, their serial process-global tests, and the contract tests that pin a wire behaviour `internal/reedengine/doc.go` lists, under their current names (D5).
- reedcli's tests are the D6 flows at tier1 and tier2, their serial process-global tests, the tier0 tables and scripted flows, and the kept tier3 test (D6).
- `cli_integration_test.go` and every rig helper it calls change no working directory (D4, D6).
- Each package has one rig support file holding no test function.
  reedcli's tier1 flow calls only the hub start, never the tmux registration.
  No helper or fixture is left unused (D4, D7).
- The critical past faults D7 lists are each still a subtest or table row that fails when that fault comes back (D7).
- Every gate passes, the `cmd/lym` tier, tier-purity, tier-sleep, cwd-mutation and tmux-isolation guards included (D4, D7).
- reedengine's and reedcli's tier1 and tier2 test functions after the cut are only the D5 and D6 flows, D5's and D6's serial process-global tests and D5's kept contract tests.
  Their tier0 test functions are D5's per-verb-family tests, D6's kept tier0 tests, the D2 and D3 tables,
  the existing tier0 tables of pure functions, such as the plan, parse and classify tables D1 names, and the source-scanning tests D7 keeps.
  render's tests are unchanged.
- Review: the change description states D8's figures for the three packages before and after, with test lines, tier1 `git_calls` and tier2 `tmux_servers`, `git_calls` and `processes`, each matched to the run's own `tier_runs` entry (D8).
- Review: `internal/reedengine/doc.go`, `internal/reedcli/doc.go` and the comment in `internal/webstercli/cli_tmux_test.go` name only tests and files that still exist.

## Notes for the plan writer

- The entry asks for one subagent per package in the plan's batches.
  reedengine and reedcli are independent, apart from D7's cross-layer deletions in reedcli, which rely on reedengine keeping the rule.
- `docs/benchmarks/test-redundancy.md` lists reed's covering tests and the kept candidates, and helps choose deletions under D7.
- The fabric rig `internal/fabricengine/broadrig_test.go` and flows `internal/fabricengine/broadflows_test.go` are the shape to follow: one test per family, named subtests, a doc comment listing the scenarios.
