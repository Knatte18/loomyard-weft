# Decision record — test-cut-shuttle

## Goal

Cut the tests of the four packages under `internal/shuttleengine/` to table tests of pure rules and a few broad flows,
following the fabric engine's cut (commits `836cd4121`, `762fdbfba`, `42172d7c2`, `1031baff2`, `de651725f`).
Each package keeps every rule tested, in a table row or a kept flow, and loses the narrow tests those cover,
the tests that re-check a lower package's rule, and the tests that pin wording or one past finding.

## Scope

In:

- `internal/shuttleengine/` (the root package), `internal/shuttleengine/claudeengine/`,
  `internal/shuttleengine/codexengine/` and `internal/shuttleengine/bashlookup/`: their test files, test helpers and test fixtures.
- Production code of those four packages only where a rule moves into a pure function (D2), with no change of behaviour.
- The ratchet entries of `cmd/lym/filelength_test.go` for a production file a rule move shrinks (D2).
- Text that names a test, helper or fixture the cut removes (D8).

Out:

- `internal/shuttleengines/`, `internal/shuttleparity/`, `internal/shuttlecli/` and `internal/testkit/shuttlefake/`:
  outside the path the entry touches.
- Replacing a standing fake with the real module or a recording, as the stand-in inventory's verdicts ask: a separate sweep.
- Any change of what a session, a wait, a gate or a launch does.

## Decisions

### D1 — The four packages under `internal/shuttleengine/` are cut, each on its own

Each of the four packages is cut by the method of D2 to D6, judged on its own rules.
`bashlookup` holds two tests of two behaviours, both already tables, and may stay as it is.
Rationale: the entry's touch path holds all four, and no other entry of the `test-cut` project names the engine subpackages.

### D2 — A rule a test proves through a run loop moves into a pure function of its own package

A decision a test today reaches only by driving a run loop through the fakes and a scripted clock, or only through a file read or an exec,
moves into an unexported pure function in the same package, with one table test.
The function takes a fact struct the package declares, which the loop fills from what it read,
and returns a decision value of the package's own type; the loop keeps its reads and effects and acts on that value.
A row builds the package's own fact struct, never another module's output, as `PATTERN-test-stand-ins` admits for a module's own state.
A moved rule goes into a new production file of its package, and a ratchet-listed file it shrinks has its entry in `cmd/lym/filelength_test.go` lowered to its new length,
or removed once the file is within the 1000-line cap.
Each family the exploration found entangled is settled here, within D3's bound:
a family that moves has the named decision extracted from its function;
one that folds only keeps its code, because the decision is pure already or its move would change a count D3 keeps, and only its tests fold;
one that stays keeps its code, and its flow shows the decision.

- Root package:
  - Wait outcome classification: the gated, ungated or held choice of `Run.expiredTurnEnd` (`wait.go`) moves, and its `allOutputFilesExist` call stays in it.
    `Run.pollEventsTick`, `Run.checkLivenessTick`, `Run.classifyStartupWindow` and `Run.classifyDeadlineExpiry` fold only:
    their decisions are the counted returns and output-file checks of D3, and the last two are separate audited methods already.
  - Startup state decision: folds only.
    The exits of `Run.awaitStartup` are counted returns, and `startupTickCap` and `Run.startRetryable` are pure already.
  - Gate transitions: three decisions move.
    They are the pending, terminal, spent-budget or re-prompt choice and the busy-pane counter rule of `Run.handleGatedBoundary`,
    the per-entry choice of state or contract error of `Run.evaluateGate`, and the due check of `Run.gateRecheckDue`, with the time passed in.
  - Attach disposition: folds only.
    `dispositionCandidate` and `leftoverThenAgeVerdict` (`attach.go`) take every fact but the output-file check as a value already,
    `attach_asking_test.go` table-tests the former, and the completion-signal scan audits the negative-verdict returns and the output-file check of both.
  - Usage-limit choice: the mapping of capability, limit reading, switch error and relaunch answer to a limit action moves out of
    `Run.switchAtLoadLimit` and `Run.switchAccountAtLimit` (`accountrelaunch.go`); `Run.usageLimited` folds only.
  - Paused-send cover check: stays.
    The cover decision is `internal/pauserecord`'s, and `Runner.pausedTarget` only branches on its answer.
- `claudeengine`:
  - Turn-end reading ladder: folds only; `newestTurnEndError` and `readTurnLimit` (`activity.go`) read a byte slice already.
  - Context-token rule over entry kinds: folds only; `latestReading` (`usage.go`) is pure already.
  - Batching-nudge breach rule: the read-slice rule of `sliceBreach` (`batchingnudge.go`) moves, with the file's line count and modification time as facts.
  - Session-name drift rule: stays.
    The rule in `SessionNameDrift` is one comparison after its transcript read, and `TestSessionNameDrift` is a table already.
- `codexengine`:
  - Batching-nudge decision: the read-slice rule of `sliceBreach` (`batchingnudge.go`) moves, as in `claudeengine`.
  - Sandbox probe exit-status mapping: the mapping to the probe's answer moves out of `runSandboxProbe` (`sandbox.go`), split from the exec.
    Its fact struct holds plain values, whether the context ended, whether the error is an exit error, the exit code and the output,
    since a row cannot build an `*exec.ExitError` with a set exit code without running a process.

Rationale: the fabric method; a table row is the cheapest home for a rule, and a production change is made only where a rule has no other home.

### D3 — The completion-signal sites stay where they are

`internal/shuttleengine/completionsignal_enforcement_test.go` scans `wait.go`, `attach.go`, `stop.go`, `apierrorretry.go`, `accountrelaunch.go` and `brokered.go` in `internal/shuttleengine/`,
and counts, per enclosing function, the returns carrying a negative verdict, a verdict sentinel or an `Errorf`, and the `allOutputFilesExist` calls.
A rule move of D2 leaves every such count unchanged:
the new pure function returns only the package's own decision value, never a negative verdict, a verdict sentinel or an error,
and the audited function keeps each counted return at its site, choosing it from that value.
A rule whose move cannot keep the counts stays in its loop, and its tests only fold.
`shuttleengine.Run.classifyDeadlineExpiry`, `shuttleengine.Run.finishedDespiteMechanismFailure`, `shuttleengine.soleFinishedCandidate` and `shuttleengine.stopOutcome`
keep their names and files, since `PATTERN-shuttle-provider-seam` names them.
Bound: the enforcement test and its audited sets stay unedited, and the test still fails on an added exit or a dropped guard in its six scanned files;
it reads none of the new files D2 creates.

### D4 — One shared rig per package

- Root package: `internal/shuttleengine/fakes_test.go` and `internal/shuttleengine/fixture_test.go` become the one rig.
  The specialised fake engines and reeds and the per-file wrappers over them fold into the standing `fakeReed` and `fakeEngine`,
  set by options for scripted data such as panes, events and failures.
  Capabilities stay opt-in by type, since production detects each by a type assertion on the engine.
  A plain `fakeEngine` holds `ForkAuditor`, `SetupScreenGuide` and `InterruptGuard`.
  The rig holds one wrapper type per capability set the tests need that adds a capability, embedding `fakeEngine`,
  and one hider type per capability set a test needs absent, embedding the `Engine` interface and the capability interfaces the set keeps, over a rig engine,
  so the branches for a missing capability, such as a fork audit, a running-turn reading, a setup guide or an input-box clearer, stay reachable.
- `claudeengine`: one file holds the transcript, hook-payload and pane line builders the families now each write.
- `codexengine`: `internal/shuttleengine/codexengine/fixture_test.go` stays the rig and takes the helpers now scattered over its test files.

Bound: a rig folds the standing fakes and adds no new kind of stand-in, no new hand-written event language and no new hand-drawn screen kind;
the standing ones stay until the inventory's sweep.
Rationale: the exploration found about twenty local wrappers rebuilding the same scripted pane, reed and run in the root package alone.

### D5 — A few broad flows per package drive the public surface

Each package gets a few flow tests that prove its reads, decisions and effects wire together, through what the package exports:

- Root package, `tier0`, over the rig of D4:
  a session flow (start a session, send, wait to a turn end, read its state, stop);
  a gated run flow (start gated, wait through a re-prompt and a pass, attach to a finished run and to one that respawns);
  a usage-limit flow (hold at the limit, switch or decline, send again);
  a startup flow (trust prompt, ready, a start that dies).
- `claudeengine`, `tier0`: the corpus replay of `internal/shuttleengine/claudeengine/corpus_test.go` over its existing recorded cases;
  a narrow parser or classifier test goes when a recorded case covers its rule, and otherwise its case becomes a row over the parser with the inline line it has.
  A recorded case covers the rule when it asserts the same outcome the narrow test asserts, over a case that reaches the same branch.
  No case is added to the corpus from a hand-written line.
- `claudeengine`, `tier0`: a `Prepare` flow asserting the settings, manifest and launch command one prepare writes.
- `claudeengine`, `tier1`: one table test that runs one rendered command per hook kind and per shell-side branch the replaced tests assert, as rows of the one table,
  each under the shell its replaced test ran it in (`sh`, or `bash` for the env-file kind),
  replacing the hook, plugin-hook, status-line and env-file tests.
  The plugin-hook kind's rows drive `RunPluginHook`, so its timeout and exit-error rules stay tested.
  For example, `TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands` asserts the mail hook's arms for the strand's own flag, another strand's flag, an empty name and an unset name,
  which no `tier0` row can reach, so each is a row.
- `codexengine`, `tier0`: a `Prepare` flow.
- `codexengine`, `tier1`: one table test that runs, under `sh`, one rendered command per guard or hook kind and per shell-side branch
  the tests in `internal/shuttleengine/codexengine/guards_run_test.go` and `internal/shuttleengine/codexengine/hookrun_test.go` assert, as rows of the one table, replacing them.
  The sandbox probe keeps one exec test, whose rows are one exec case and the two that pin how exec reports a probe that did not run,
  a missing executable and a signalled probe;
  only the mapping of an exit status the exec already returned becomes `tier0` rows (D2).

A flow asserts outcomes the package exports or records, never an unexported field.
Rationale: the fabric method; one flow per shape of use proves the wiring that the rows of D2 leave out.

### D6 — What the cut deletes and keeps

Deleted:

- A narrow test whose rule a row of D2 or a flow of D5 covers.
  The kept row or flow covers the rule when it asserts the same outcome the deleted test asserts, over a case that reaches the same branch;
  otherwise the case becomes a row of the kept test.
- An assertion that re-checks a lower package's own answer, such as `internal/shellguard`'s rows or `internal/configengine`'s layering;
  the shuttle decision over that answer stays tested through the real lower package or as a row over the package's own fact struct (D2).
- A test that pins the static wording of a notice, steer text or message; an assertion on a value Go fills into the text moves to a row or flow.
- A test that exists for one past finding, unless its case broke before or guards something critical, and no kept test catches its break, in which case it becomes a row.
- Every helper, wrapper, export-for-test and hand-written fixture file nothing reads after the cut.

Kept:

- The enforcement tests: `internal/shuttleengine/seam_enforcement_test.go`, `internal/shuttleengine/promptengine_enforcement_test.go`,
  `internal/shuttleengine/modelchoicemapping_enforcement_test.go` and `internal/shuttleengine/completionsignal_enforcement_test.go`.
- `codexengine`'s check that the installed guards cover every shell-guard row.
- The `tier3` contract tests, such as `internal/shuttleengine/claudeengine/selfreading_contract_test.go`.
- `internal/shuttleengine/claudeengine/resume_linux_test.go`'s test of a holder in another PID namespace, which no lower tier can prove.
- `internal/shuttleengine/tentcredentials_test.go`'s `tier1` test, which drives the real `internal/tenting` probe.
- The row of `internal/shuttleengine/claudeengine/transcriptread_test.go` that holds `internal/testkit/shuttlefake/tokencount-run-reads.json` to the real reader,
  with the `tokencount-run` fixtures it reads.
- A case that guards something critical, one whose break lands wrong code, loses data, or corrupts a record or run state,
  keeps a row, or stays asserted by a kept row or flow that covers it as the first Deleted bullet defines, even when it did not break before.
- Every recording, a testdata file that names its source or carries a real session's ids, each still read by a `tier0` test, as `PATTERN-test-stand-ins` requires.
  The files under `internal/shuttleengine/testdata/` and `internal/shuttleengine/claudeengine/testdata/` are each judged by that test,
  so a hand-written fixture there that names no source and carries no real session's ids goes when nothing reads it.
  When a deleted test is the only reader of a recording, the row or flow that takes its rule reads that recording;
  a recording whose only reader goes with no rule moving, such as a wording pin, goes with it.
- A test that a `pattern/*.md` background or another run's decision record names as the home of a rule keeps its name, and the tests folded into it become its rows:
  `TestRunner_StartsSessionsInTenter`, `TestTentAccount`, `TestCodeRunConfinement`, `TestRevivalLine`, `TestTentReach` and `TestRunner_Brokered` among them.

A test carrying `//testtiming:keep` is judged like any other; its marker goes with it when it goes.
Rationale: the entry's method, and the test-economy rule that a case gets its own test only when it broke before or guards something critical.

### D7 — The change description states each package's figures before and after

For each of the four packages the change description gives, before and after:
the test lines (`wc -l` over the package's `*_test.go`), the count of top-level test functions other than `TestMain`,
and the `tier1` git calls and processes in the `latest` entry of the package's `tier: 1` row of `lym gate report --slug test-cut-shuttle`'s `package_costs`,
the newest cost a gate run of this task measured of that package in that tier.
The before figures are measured on the unchanged packages: the lines and counts at the merge base,
and the costs read right after a whole-package `tier1` gate call over the four packages, run with `--no-carry` before the run's first change to them.
The after figures are read right after the run's own last whole-package `tier1` call over them, also run with `--no-carry`.
The before and the after call are each `lym gate test --tier 1 --no-carry --host local` over the four packages,
and a call counts as a measurement only when it passed;
a call that fails is run again, and its figures are read only once one passes.
The evidence that the tier ran over the four packages is the call's `tier_runs` entries in `lym gate report --slug test-cut-shuttle`,
each with the call's `call_id`, `tier: 1` and host,
and each package's `latest` entry whose `measured` time falls in the same second as that run's `start`.
Rationale: the entry's done-when; `PATTERN-test-speed` states a cheaper-test aim in its counts, never in seconds.

### D8 — Text that names a removed test follows the cut

A comment, `doc.go` paragraph, `pattern/*.md` background or row of `docs/research/no-fake-other-modules/shuttle-reed.md`
that names a test, helper, fake type or fixture file the cut removes is updated to name what replaced it, or drops the name.
A background's edit changes no PATTERN entry line.
The inventory's verdicts and its preamble do not change, since the cut acts on no verdict.
`docs/benchmarks/test-redundancy.md` is a measurement report and stays as it is.
Rationale: a name left pointing at a deleted test misleads the inventory's sweep and the next reader.

### Added after Discussion (parent, 2026-12-19): Deletion goes by the redundancy report, one card per package

Decision: The plan gives the deletion of narrow tests one card per package, working from the list that go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./<package> prints, and never one card per test. The planner writes cards only for the new broad flows and the core rows; the coder deletes every listed test whose rule a kept row or flow holds, and the report run after the cut is the proof that no deleted test was the only holder of a rule.

Rationale: The operator's call (2026-12-19): deleting tests is mechanical once a tool names the redundant ones, and per-test cards spend planner quota on work that needs no design.

### Added after Discussion (parent, 2026-12-19): Round-2 findings F1 and F2 are taken as the review wrote them

Decision: F1: D4 keeps one wrapper type per added capability set and one hider type per absent capability set embedding only the Engine interface, so the branches for a missing fork audit, running-turn reading and setup guide stay reachable. F2: D7's before and after calls are each lym gate test --tier 1 --no-carry --host local over the four packages, a call counts only when it passed with no failed package, and the proof the tier ran is the call's tier_runs entries in lym gate report --slug test-cut-shuttle.

Rationale: The segment is accepted at its hard cap with these two MEDIUM findings open; recording them here makes the plan carry the review's fixes instead of losing them.

### Added after Discussion (parent, 2026-12-19): The redundancy report runs per task with tier tags into its own scratch file

Decision: Every redundancy run of this task is go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./<package>[,./<package>...] -out .scratch/test-redundancy-<task slug>.md, with tier2 added to the tags when a measured package holds tier2 tests. It replaces the integration,tmux spelling in this record's earlier entries. The file is not committed; the plan names the stderr line 'redundancy: <pkg> (<n> tests)' and the report's candidate list as the evidence.

Rationale: With integration,tmux tierSelection judges tier0 alone, so every tier1 test lands in no coverage; tier tags are refused by the committed report's tags header, and ten concurrent test-cut runs splicing docs/benchmarks/test-redundancy.md would conflict at landing.

## Constraints

- Discussion-time snapshot at base `215fa5d7b`, 2026-12-19, for scale; D7's measurements are the figures the change states:

  | Package | Test lines | Top-level tests, `TestMain` included | `tier2` baseline git calls | `tier2` baseline processes |
  |---|---|---|---|---|
  | `shuttleengine` | 32701 | 278 | 0 | 0 |
  | `shuttleengine/claudeengine` | 18657 | 214 | 0 | 82 |
  | `shuttleengine/codexengine` | 4808 | 64 | 0 | 26 |
  | `shuttleengine/bashlookup` | 165 | 3 | 0 | 0 |

  Lines and tests from `wc -l` and `grep '^func Test'` over each package's `*_test.go`;
  costs from the hub's `tier: 2` baselines in `lym gate report --slug test-cut-shuttle`'s `package_costs`,
  which held no `tier1` row and no newest cost for these packages.
- `PATTERN-test-speed`: every test opens with its `tiergate.Require`; a flow sits at the lowest tier its real modules run in;
  no package's cost baseline is raised.
- `PATTERN-test-only-code`: a pure function moved by D2 is called by production; an export-for-test nothing calls after the cut goes (D6).
- `PATTERN-file-length`: a new production file stays within 1000 lines; a ratchet-listed file does not grow, and its entry follows it down, or goes once the file is within the cap (D2).

## Auto-mode assumptions

- D1, D2 and D4 were auto-picks; the question ledger gives each.
- No cap test guards against the tests regrowing; the package cost baselines and the time budget hold that line.

## Open risks

- `tent-policy-agent-cache`, in Plan, changes `internal/shuttleengine/tenter.go`, `internal/shuttleengine/tentaccount.go` and `codexengine`'s home setup.
  Its plan edits `internal/shuttleengine/tenter_test.go`, `internal/shuttleengine/tentcredentials_test.go`,
  `internal/shuttleengine/accountrelaunch_test.go` and `internal/shuttleengine/fixture_test.go`,
  and its record names `TestRunner_StartsSessionsInTenter`, `TestTentAccount` and `TestCodeRunConfinement` as the homes of its rows.
  D6 keeps those names, but whichever run lands second meets merge conflicts in those files, and rows the other adds may need folding again.
  For the parent: make this task depend on `tent-policy-agent-cache`, or let the later landing resolve the conflicts.
- For the parent: should a test-cut note be filed for `internal/shuttleengines`, `internal/shuttleparity` and `internal/shuttlecli`,
  which lie outside this entry's touch path and which no other `test-cut` entry names?

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - d4-options-cannot-remove-capability (class design, severity MEDIUM, open in rounds 1, 2)
  - d7-cost-source-cannot-measure-run (class design, severity MEDIUM, open in rounds 2)
<!-- /lym:carry-over Discussion-Review -->

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F4 (class decision, severity MEDIUM, open in rounds 1)
  - after-figures-stale-tree (class scope, severity MEDIUM, open in rounds 1)
  - claude-hook-table-windows-coverage (class decision, severity MEDIUM, open in rounds 1)
  - codex-creel-stub-text-file-busy (class design, severity MEDIUM, open in rounds 1)
  - default-reprompt-line-unasserted (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: none of the four packages has more test lines or top-level tests than at the merge base, `internal/shuttleengine`, `internal/shuttleengine/claudeengine` and `internal/shuttleengine/codexengine` each have fewer, and every gate passes.
- D2: each decision D2 names as moving ends as an unexported pure function called by the function that held it,
  with one `tier0` table test whose rows hold the cases the deleted tests asserted, each row building the package's own fact struct;
  the flows of D5 pass over it.
- Review: D2 — no change of behaviour; the diff of each moved rule's production code only extracts the decision and calls it,
  the rule sits in a new file, and each shrunk ratchet-listed file's entry in `cmd/lym/filelength_test.go` is lowered to its new length,
  or removed once the file is within the 1000-line cap.
- D3: `internal/shuttleengine/completionsignal_enforcement_test.go` passes, and the diff leaves that file unedited.
- Review: D3 — no function in a new file D2 creates returns a negative-verdict marker the scan lists
  (`OutcomeDied`, `OutcomeTimeout`, `OutcomeAPIError`, `verdictRespawnEligible`, `verdictError`, `runOutcomeStopped`, `errStrandNotTracked`, `errStrandPaneBindingCleared`) or an `Errorf`.
- Review: D4 — each package's rig is one file set, and no test file outside the package's rig files declares a fake engine, fake reed or pane wrapper type;
  no new kind of stand-in appears in the diff, and no corpus case is added.
- D5: the flows listed in D5 exist at their tiers; each root package flow drives only exported `Runner` and `Run` calls and asserts outcomes, run records or reed calls the rig records.
- D5: the `claudeengine` and `codexengine` `tier1` tables each run one rendered command per hook or guard kind and per shell-side branch the replaced tests asserted,
  and each package's `tier1` process count from D7's after figure is not above its before figure.
  The comparison counts the processes the tests start through `execkit`;
  the plugin-hook rows drive `RunPluginHook`, which starts its command with `os/exec`, so they go uncounted before and after.
- Review: D6 — for each deleted test, the change description's per-package list names the row or flow now holding its rule and the kept assertion that fails on its break,
  or names it as a wording pin, a lower package's own answer, or a past finding with no kept break that guards nothing critical.
- D6: the tests D6 keeps remain and pass, under the names D6 lists.
- Review: D7 — the change description holds, per package, test lines, top-level tests other than `TestMain`, `tier1` git calls and `tier1` processes before and after,
  measured as D7 says, with each measuring call's `tier_runs` entries from `lym gate report` as evidence that the tier ran over the four packages.
- Review: D8 — no comment, `doc.go`, `pattern/*.md` background or row of `docs/research/no-fake-other-modules/shuttle-reed.md` names a test, helper, fake type or fixture the diff removes.

## Notes for the plan writer

- The root package, about two thirds of the test lines, splits by the families of D2 over several cards, with its rig card first;
  in each package the rig card precedes its flow and fold cards.
- D7's before costs need a whole-package `tier1` gate call with `--no-carry` and `--host local` before the first card that changes the four packages.

## Rulings

<!-- lym:ruling arbiter-r1-38a096 -->
- Ruled by arbiter on 2026-12-19, on finding F4, at round 1 at Code-Bouncer of run test-cut-shuttle: Keep the !windows constraint on claudeengine/hookcmd_integration_test.go and accept that the package's tier1 hook table no longer compiles on Windows; every rule it replaced still sits in a row that runs on every other host, the Windows-rendered env-file rows included.
<!-- /lym:ruling arbiter-r1-38a096 -->
