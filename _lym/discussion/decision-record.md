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
- `pruneWindowGroups` in `internal/reedengine/ownwindow.go`;
- the strand-window target choice in `internal/reedengine/windowtarget.go` (`markedStrandsWindow`, `strandWindowTarget`);
- the live, foreign or unprobeable classification inside `classifyRecordedSessionLocked` in `internal/reedengine/generation.go`;
- the dead-holder name reclaim inside `strandNameLocked` in `internal/reedengine/strand.go`;
- the argv choices `shellOptionArgvs` and `statusFormatPinArgvs` in `internal/reedengine/windowsize.go`, which are pure already and get table rows.

An extraction keeps each verb's tmux calls as they are: the same reads in the same order, and no probe added.
A decision whose next read depends on an earlier decision, such as the generation classification, splits into staged pure functions, one per read.
A decision that is only a conjunction of flags and one read, such as `reviveDueLocked`, gets no table of its own; its family flow covers it.
Plan maps the full set: every decision a deleted test proved gets a row or a kept flow (D7).

Rationale: this is the fabric method's first step (`836cd4121`), and it is what lets D5 delete the per-file real-tmux twins.
Keeping the call sequences is what keeps every `tmuxrec` replay that reaches reed, in its own and other packages, answering.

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
  The per-file rigs with one owner fold into it or go with their tests: `fakeStrandOps`, `listingLog`, `listerEnv`, `runVerb`, `statusNames`, `listRows`, and `eventually` and `settled` from `internal/reedcli/placewindowchild_integration_test.go`.
- Server sharing, in either package:
  - A subtest takes `tmuxkit.PackageServer`, or a hub server its flow shares, only when it names its own sessions, kills no server, and asserts nothing about the server's whole session set or client set.
  - A subtest that attaches a client or reads every client on the server takes its own key.
  - A subtest that runs `down`, `kill-server` or teardown takes its own hub and key.
  - A subtest that asserts on reed's own server start, its debug logs or its recovery after a kill registers its key after reed's first boot, per `PATTERN-test-isolation`'s hermetic servers section.

Rationale: this matches `762fdbfba`'s one rig per package.
Sharing a server across subtests is what cuts the tier2 `tmux_servers` count.
The exceptions keep each subtest proving what it proved before.

### D5 — reedengine's broad flows

The tier2 tests become one broad test per family, each with named subtests over the rig:

1. Strand lifecycle: up, add including if-absent and name reclaim, paste-submit, remove including the sole strand, down, and revival or resume after a server rebirth.
   The sole-strand removal now in `contract_integration_test.go` is a kept subtest here.
2. Windows and layout: own window, window order, Selvage pane and its healing, follow, window target and shared-window resize.
3. The attached client, through ptykit: attach, bar, bindings, button click, remote-control marks, activity, and the mouse and tmux.conf boot.
4. The server: server config pins, `reed.tmux_conf`, log prune, stop server, down's force kill of hangup-immune children, generation, and the panes listing and its reconcile.

A family test calls `t.Parallel` and runs its subtests in parallel.
The subtests that set process-global state, such as `t.Setenv("HOME", …)` in today's server-config and ensure-session tests, go into one serial test of their family, which names that state in a comment.

Each test of `internal/reedengine/contract_integration_test.go` that pins a wire behaviour listed under `internal/reedengine/doc.go`'s multiplexer contract stays a test of its own.
These include `TestMultiplexerContract`, `TestExactSessionTargetsNeverPrefixMatchSiblings`, `TestSessionNameRewriteIsSilentAndExactTargetsMissIt` and `TestDisplayMessageDoesNotErrorForAnAbsentSession`.
Its other tests fold into the families above.

Each per-file `_RealTmux` twin either folds into its family as a subtest that proves an effect, or is deleted where a D2 table row decides the same thing.
The tier0 `fakeTmux` tests that re-check a pure rule a table already holds are deleted.
Those that pin a tmux call sequence, such as paste-submit's single invocation, fold into one tier0 test per verb family.
Plan may merge two families into one test, but never splits a family back into per-file tests.

### D6 — reedcli's broad flows

- tier2:
  1. CLI lifecycle, kept in `internal/reedcli/cli_integration_test.go`, the path `cmd/lym/cwdmutation_test.go` and a comment in `internal/webstercli/cli_tmux_test.go` cite.
     It covers cold hub refusals, state file, up, add, naming and list, status, `--unless-name`, attach, remove detached and foreground, the retiring field of status, debug-log prune, Selvage keep-alive, down and teardown.
     It replaces `TestCommand_ColdHub`, `TestStrandNamingAndList`, `TestSmokeColdStart`, `TestSmokeAttach`, `TestSmokeDebugLog`, `TestSmokeSelvage` and `TestSmokeTeardown`.
  2. Recovery:
     - a stale state file whose strand the CLI restores;
     - an orphan session whose remove never kills a sibling's panes;
     - resume after the server is killed.
     `TestSmokeCrashRecovery` folds in here when it needs no LLM.
  3. Watchdog: daemon start, discover signal, reap by exact name with the in-flight mark cleared, and its exits.
     It replaces `TestWatchdogDaemon` and `TestWatchdogReap`.
- tier1: one window flow over a hub that drives the window, placement, retile, enter-session, end-pair-processes and OOM-notice mailbox verbs end to end.
  It replaces the window, placement, title, hand-terminal, enter-session, end-pair-processes and OOM integration files.
- tier0: the existing tables and the scripted flows `TestRunBarPush_PushesOnItsCadenceAndAtOnceOnASignal` and `TestWatchdogCmd_ExitsZeroBeforeOrInsteadOfLooping` stay, trimmed where a row repeats another.
- tier3: `TestSmokeClaudeResumeRecallsCodeword` stays, since only a live session shows a transcript that stops persisting.

The reedcli flows assert what the CLI wires: its envelopes, state file and the strands it leaves.
They do not re-check a reedengine rule's cases.

### D7 — What is deleted

A test is deleted when one of these holds:

- a D2 or D3 table row, or a kept flow, covers its behaviour;
- it re-checks a rule a lower package tests:
  - in reedcli, `TestSmokeSessionReconcile`, `TestSmokeUpRefusesAWorktreeNameTmuxWouldRewrite` and the rule cases of `TestRemoveDetach` and `TestStatus_ReportsRetiringPerStrand`, which reedengine tests;
  - in reedcli, `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand`, which reedengine's sole-strand subtest covers (D5).
    Its psmux run on Windows is given up, since its own comment says the behaviour is not backend-specific;
  - in either package, a test of `agentname`'s naming or `shell` quoting rules;
- it pins only error wording;
- it pins one past fault that is not critical by the test-economy rule, such as `TestSmokeSwitchDeclinesStencilSeedPass`, which asserts only an empty stderr.

Plan reads each test before deleting it.
A test carrying `//testtiming:keep` is deleted only when its replacement row or subtest asserts what the marker's reason names.

A refusal stays asserted by its error kind or sentinel, by an envelope field, or by refused-or-allowed in a table, inside a flow or table.
A past fault that is critical is kept as a subtest or row of its family, never as a test of its own.
Critical means the fault lands wrong code, loses data, or kills or corrupts another worktree's session or processes.
These are critical:

- a remove from a copied `reed.json` that kills a sibling's panes;
- an unreadable worktree root read as gone (`TestWorktreeRootGoneAndHubIsLiveDir`);
- exact-name targets matching by prefix, held by the contract tests;
- a reap kill target matched by prefix;
- down leaving hangup-immune pane children alive.

The source-scanning tests `internal/reedengine/panebin_enforcement_test.go` and `internal/reedengine/selvagepane_enforcement_test.go` pin a code shape a PATTERN rule names.
They stay.
Helpers and fixtures nothing uses after the cut are deleted, `fakeTmux` helpers included.

### D8 — Before and after figures

The change description gives, for `internal/reedengine`, `internal/reedengine/render` and `internal/reedcli`:

- test lines, from `wc -l` over the package's `_test.go` files at the merge base and at the head;
- tier1 `git_calls`, from `lym gate report`'s `package_costs` for that package and tier;
- tier2 `tmux_servers`, `git_calls` and `processes` from the same report.
  Reed's cost sits in tier2, and reedengine's tier1 git calls are already zero.

The before figures are each package's newest measured run (`latest`), read on 2026-12-19:

| Package | tier1 git_calls | tier2 git_calls | tier2 tmux_servers | tier2 processes |
|---|---|---|---|---|
| reedengine | 0 | 0 | 43 | 144 |
| reedengine/render | 0 | 0 | 0 | 0 |
| reedcli | 655 | 782 | 25 | 1036 |

The after figures come from one uncached run of each tier per package at the head:
`lym gate test --no-carry --tier <n> ./internal/<pkg> -- -count=1`, naming the one package.
`lym gate report` read right after gives them.
The proof that a figure is that run's: the package's `latest.measured` falls inside that run's own `tier_runs` entry on this task's row, on the same host.

Rationale: the entry asks for test lines and tier1 git calls, and `PATTERN-test-speed` says a cheaper-tests aim states its result in `package_costs` counts, never wall seconds.
The tier2 counts are added because tier1 alone shows no change for reedengine.
Latest against latest compares one run with one run; the baseline is a ratcheted minimum.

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
  - `cmd/lym/cwdmutation_test.go` lists `internal/reedcli/cli_integration_test.go` in an allowlist entry, whose reason names the `clihelp.ExecuteIn` seam, and in a `//lym:watch` line.
  A renamed or deleted file updates or drops its entry, and the CLI lifecycle flow keeps that seam.

## Auto-mode assumptions

- D1, D5, D6 and D8 are auto-picks; the support log's question ledger holds each one's reason.

## Open risks

- None beyond the bounds the decisions state.

## Acceptance criteria

- No rule is left untested.
  Each D2 and D3 decision is a pure function, or a set of staged ones, with a tier0 table, called from production (D1, D2, D3).
  Every rule a deleted test proved has a table row or a kept flow subtest (D7).
- The tmux call sequences are unchanged: `internal/testkit/tmuxrec`'s tier0 replay of every recorded scenario passes, as do the other packages' tests that replay through it (D2).
- reedengine's tier2 tests are the D5 family flows, their serial process-global tests, and the contract tests that pin a wire behaviour `internal/reedengine/doc.go` lists, under their current names (D5).
- reedcli's tests are the D6 flows at tier1 and tier2, the tier0 tables and scripted flows, and the kept tier3 test (D6).
- Each package has one rig support file holding no test function.
  reedcli's tier1 flow calls only the hub start, never the tmux registration.
  No helper or fixture is left unused (D4, D7).
- The critical past faults D7 lists are each still a subtest or table row that fails when that fault comes back (D7).
- Every gate passes, the `cmd/lym` tier, tier-purity, tier-sleep, cwd-mutation and tmux-isolation guards included (D4, D7).
- The test functions after the cut are only these: the D5 and D6 flows, D5's serial family tests and kept contract tests, D5's tier0 per-verb-family tests, D6's kept tier0 tests, and the D2 and D3 tables, each at the tier its decision states.
- Review: the change description states D8's figures for the three packages before and after, with test lines, tier1 `git_calls` and tier2 `tmux_servers`, `git_calls` and `processes`, each matched to the run's own `tier_runs` entry (D8).
- Review: `internal/reedengine/doc.go`, `internal/reedcli/doc.go` and the comment in `internal/webstercli/cli_tmux_test.go` name only tests and files that still exist.

## Notes for the plan writer

- The entry asks for one subagent per package in the plan's batches.
  reedengine and reedcli are independent, apart from D7's cross-layer deletions in reedcli, which rely on reedengine keeping the rule.
- `docs/benchmarks/test-redundancy.md` lists reed's covering tests and the kept candidates, and helps choose deletions under D7.
- The fabric rig `internal/fabricengine/broadrig_test.go` and flows `internal/fabricengine/broadflows_test.go` are the shape to follow: one test per family, named subtests, a doc comment listing the scenarios.
