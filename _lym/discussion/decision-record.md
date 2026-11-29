# Decision record — recorded-llm-session-standin

## Goal

Build the recorded LLM-session stand-in that `PATTERN-test-stand-ins` asks for, below the provider engines and reed,
with its recordings, its `tier0` reader test and its `tier3` contract tests.
Then move the landing queue's session-turn rows in `internal/loomcli/finalize_queue_integration_test.go` onto it,
so those rows drive the real `mergeresolve.Resolver.Resolve`, the real `seatengine.Engine`,
the real `shuttleengine.Runner` and the real Claude engine,
in place of `shedfake.MergeShuttle` and the fixer seat fakes.

## Scope

In:

- A new kit `internal/testkit/llmrec` (new): recorder, recordings, replay world, scenarios, and its own tests.
- The engine seams the recorder and the replay need, reached only through `internal/shuttleengines`,
  and the runner seams of D3.
- The recorded scenarios of D6: a resolved merge conflict, a fixer turn that fixes, a fixer turn that fixes nothing,
  and a fix review that rejects.
- `tier3` contract tests that record each scenario again, and `tier1` replay tests of each scenario,
  in the package that issues its session.
- The landing queue rows of `internal/loomcli/finalize_queue_integration_test.go` that use `resolvingShuttle`,
  `spentFixerSeats`, `fixingSeats`, `finalizingSeats` or the default empty `shedfake.MergeShuttle`.
- Doc and PATTERN background updates naming the new stand-in.
- One board note for the session fakes this task leaves.

Out:

- The Codex engine: no Codex recording and no Codex replay.
- Other packages' session fakes, which D9's note names.
- Any change to how a production session launches, types, waits or reads, beyond the unset seams of D3
  and the stamp-time variable's entry in the Claude engine's scrub.

## Decisions

### D1 — One kit, `llmrec`, stands in for the provider session below the engine and reed

`internal/testkit/llmrec` (new) holds the one stand-in for an LLM provider session.
A recording is one scenario's session as the real world saw it:
the tmux answers in `tmuxrec`'s call format, and the provider's effects, each carrying its offset from the run's start.
A replay world builds the real `shuttleengine.Runner` over the real engine set from `internal/shuttleengines`
and a real reed built by `reedengine.NewOver` over the replay's `reedengine.Outside`.
Every repository module above tmux and the provider runs for real.
`llmrec` builds on `tmuxrec` for the tmux part: call shape, placeholder bindings and answer matching are `tmuxrec`'s,
exported from it where `llmrec` needs them, never copied; `llmrec` adds the recorded offset beside each call.
`llmrec` never imports a concrete engine; it reaches the Claude engine through `internal/shuttleengines`.
The world's runner sets no session-end usage recorder, so no `shuttleengines.RecordReaders` reader is reached.
The kit also builds a world with no recording, whose every call is unanswered, for a test that expects no session.

Rationale: the provider session reaches lym through two modules, its screens through reed and its files through the engine.
One recording holding both keeps one stand-in per boundary,
and reusing `tmuxrec` keeps the tmux boundary's single stand-in single.

### D2 — A recording holds four kinds of provider effect

Besides tmux calls, a recording holds these effects:

- **hook**: one hook invocation, by its event and the payload the provider handed it on standard input.
  Replay runs every command the run's own `settings.json` declares for that event, with the recorded payload on stdin,
  save creel's after-tool mail hook and its idle waiter, the separate creel entries.
  In a hub run the Stop event's command is `creelStopHookCommand` (`internal/shuttleengine/claudeengine/settings.go`),
  which merges the events recording with creel's turn-end delivery; replay runs it whole.
  Bound: its delivery step calls `lym` only when the strand's mail flag file stands, and a replay world never creates that flag.
  The edit-record hook (`editRecordHookCommand`, `lym shuttle <edit verb>`) and the batching-nudge hook
  (`batchingNudgeHookCommand`, `lym shuttle <batching verb>`) call a bare `lym`.
  They are installed whenever `shuttle.edit_loop_edits` is above 0 in a non-interactive run
  and `claude.batching_nudge.enabled` is true, and both are on in the templates.
  Each replayed command reaches the `lym` that D5's spawn puts first on its `PATH`.
- **provider file**: a file the run's session wrote under the provider config directory, within D3's provider-file bound,
  with its content as recorded.
- **worktree write**: a file the agent wrote under a bound root
  (the worktree, or an output file the session's spec names in the run's scratch directory),
  with its content as it stood after the write.
- **commit**: a single-parent commit the agent made on the worktree's branch, by its message and paths.
  Replay makes it through a committer the test hands the world, since a kit runs no git.

The recorder takes each hook invocation from the capture step of D3, one capture file per invocation,
each named by the sequence number of D3's capture step,
so concurrent hooks never interleave and keep the order of their captures;
it takes provider files from the config directory,
and worktree writes and commits by comparing the bound roots, through a git reader the test hands it.
It watches the capture directory beside the tmux calls,
and snapshots the bound roots and the provider files at each tmux call and whenever a new capture file appears.
Each effect takes the offset of the snapshot that first shows it,
and the tmux call or captured hook that follows that snapshot.
Bound: writes between two snapshots collapse into the last content,
and a file written and then restored between two snapshots leaves no effect.
The worktree root's comparison reads git's view of the worktree:
its tracked files, and the untracked files git does not ignore.
That view never holds the git directory,
and it leaves out `.lym/` and the `_lym` junction through the `.git/info/exclude` entries
fabric's junction wiring (`fabricengine.WireJunctionsWith`) writes for a pair worktree.
So the hook commands, the committer, the gate's verify files, reed's state and locks and the run-end stamp,
which lym writes there while a session lives, are never effects.
The scratch directory is a root only for the output files the session's spec names (`shuttleengine.Spec.OutputFiles`),
so a stale report renamed aside there is no effect either.
Bound: an agent write to a path git ignores, `.lym/` among them, outside those output files
is neither recorded nor refused.
The recorder refuses to save a recording whose session changed something no kind expresses:
a path outside the bound roots, a deletion, an index change, a commit while a merge is in progress,
or any other ref change.
An index change is an index that, when the session ends, differs both from its state when the session started
and from the worktree branch's HEAD tree,
so neither a commit's own index update nor a merge's index the session leaves as it found it is a refusal.
A shell command the agent ran is never replayed, only its expressible effects.

Rationale: running the run's own hook commands keeps lym's hook glue and verbs real,
so the kit writes no lym format by hand.

### D3 — The session-facing reads take seams, filled only by `llmrec`

The Claude engine takes these seams:

- its provider session id source;
- its `lym` path for hook commands;
- its provider home and config directory, for every reader of them in the engine: transcript, registry,
  account environment and config;
- its reads of the provider process: liveness and start time;
- a hook stamp time: the events recording command takes its stamp time from a variable when set, else from `date`;
- a hook capture step, set only while recording, that copies each hook invocation's input to a capture file
  named by the invocation's sequence number.
  The step takes its number by an exclusive create (`set -C`) of the lowest free number,
  retried on the next number when the create fails,
  so concurrent invocations never share a number and take the order of their creates.

They reach the engine only through an entry point of `internal/shuttleengines` that takes caller seams
and the worktree, as `shuttleengines.NewForWorktree` takes it, so a recorded launch is the one production sends.
`internal/shuttleengines` also exposes the Claude engine's project-directory rule, which D4's bindings use.

The runner takes two seams beside `shuttleengine.Runner.SetClock`:

- a run-id source, which names the run directory that the launch pointer, the settings path and every hook command's events path sit in;
  an unset source keeps `newRunID` in `internal/shuttleengine/rundir.go`;
- its send settle and pane-probe sleeps: `requireReadyAgentPane` and `playInputsSent` in `internal/shuttleengine/run.go`
  take the clock `shuttleengine.Runner.SetClock` sets as a parameter, in place of the package var `inputSleep`,
  and the tests that swap that var set the clock instead.

`llmrec` alone fills them, with the session id and the run id the replay binds for the recording's placeholders,
a config directory under the test's temp tree, process reads from the recording, and the `lym` path the test hands the world.
The recorder reads the run id the runner minted from the run directory's name and records it as a placeholder.
A recording world fills the config directory with the operator's logged-in one and sets the capture step.

The recorder takes from the config directory only the files under the session's own transcript directory,
named by the recorded session id, the registry entry whose content names that session id,
and a closed list of other paths the kit names, which starts empty and grows only by a change to the kit.
Every other file of the config directory is left out of the recording,
so credentials files and other sessions' files never enter one, and other live sessions' writes never block a save.
A replay that reads a file left out fails the replay check D6 runs before a save, so that recording is never saved.
The operator's config-directory path, in the launch line's `CLAUDE_CONFIG_DIR` export and wherever else it shows,
is the config-directory placeholder, which a replay binds to the world's config tree,
so no home path lands in `testdata`.

Bound: an unset seam keeps today's behaviour, and no production launch path sets one;
`lym shuttle manifest` and the parity test keep filling only the hook runner and sandbox probe.
The capture step adds one hook command per event while recording, so the recorded session's settings differ
from production's by that command alone; the tmux calls the recording matches carry no settings content.
The stamp-time variable joins the names `claudeengine.ScrubbedEnv` returns, so reed's server never inherits it.
Any process whose environment still carries it, such as one a replay spawns, stamps that process's events,
which feed the wait loop's time terms.
Bound: edit records keep the engine's wall-clock stamp in replay, since `Claude.RecordEdit` stamps them from `time.Now`.
The world's runner sets no notifier (`shuttleengine.Runner.SetNotifier`),
so the edit-loop watch returns before it reads them, and replay leaves that watch untested.

Rationale: without these seams a replay would mint a random session id and run directory the recorded launch cannot match,
read the operator's real `~/.claude`, probe pids no process holds, and stamp events in a time the runner does not keep.

### D4 — Replay answers only what was recorded, on one clock the recording drives

Every value lym chose is a placeholder, bound to the replaying test's own value:
the bound directories, reed's session name, the hub shortname, the slug, strand names and guids,
the provider session id, the run id, the config directory and the `lym` path.
They are bound in tmux arguments and standard input, hook payloads, provider files and worktree effect paths alike.
A binding also covers the forms derived from those values, each by the rule that derives it:

- the encoded project directory under the config directory's projects tree, derived from the bound cwd
  by the Claude engine's rule (`projectDirUnder` in `internal/shuttleengine/claudeengine/transcriptread.go`),
  reached through `internal/shuttleengines`;
- the registry file name and the pid, from the recorded pid that the process seam answers;
- the transcript path in hook payloads, composed of the bound config directory, project directory and session id.

The kit's `tier0` test pins, for each recording, that the engine's rule over the recorded cwd
gives the project directory the recording holds, so a Claude version that encodes differently fails it.

What shapes the launch beyond those values, such as the model, effort, skills, flags and turn limit, is no placeholder:
each scenario names its config, and the recorder and every replaying test set it through `configengine`.

A tmux call the recording holds no answer to fails in reed, naming the call, and the world fails the test at cleanup.
The world's runner takes a replay clock through `shuttleengine.Runner.SetClock`.
Its time jumps forward to each call's recorded offset as the replay passes the call, never back,
and each sleep, the runner's send settles and pane probes among them, returns at once and advances the time by its duration.
An effect fires when the replay passes the call it preceded or when the clock reaches its offset, whichever comes first,
so an effect the wait loop reads between tmux calls still arrives.
Hooks replay in their capture sequence,
and the file effects a hook's snapshot first shows fire before that hook replays.
Bound: a write the agent made after the hook but before its snapshot also fires before the hook.
Each replayed hook takes its stamp time from the replay clock through D3's stamp-time variable,
so the events file's stamps and the runner's clock share one time base.
Bound: that time base covers the events file's stamps alone, and edit records keep wall-clock stamps under D3's bound;
transcript timestamps stay as recorded,
so an interrupt time the interrupt reader takes from a transcript is on the recording's wall clock;
no scenario records an interrupted turn.
A replay out of answers ends, through reed's failure or the run's deadline, and never hangs.
The prompt file's content is not matched: the pane receives only the launch pointer line, whose paths are placeholders.
A recording's source names the command, date, Claude version, tmux version, OS, engine and model choice.
A test that replays a recording sits in a file whose name or build constraint compiles it only on the recordings' OS.
`Remaining` lists effects no call reached, for the test to check.

Bound: a prompt stencil change goes unseen by replay until the scenario is recorded again.

Rationale: matching what lym sends keeps the stand-in honest about lym's side;
one clock keeps the runner's time terms where they stood when recorded.

### D5 — Replays run in `tier1` in the issuing modules; the readers run over every recording in `tier0`

Replay spawns the run's hook commands and the `lym` they call, so a replay test is `tier1`, with a `lymbin`-built `lym`.
The kit's `tier0` test runs the Claude engine's readers over every recording without spawning:
the startup classification of each recorded screen, the hook payload readers over the recorded payloads,
and the transcript reading, each compared with the readings the recording stores.
The events file's reading, over the lines the real hook commands write, runs only in the `tier1` replay tests.
Each scenario's `tier1` replay test sits in the module that issues its session, beside its `tier3` recording test,
and builds the session's spec from that module's real code:
`internal/mergeresolve` replays `conflict-resolved`, and `internal/landingshed` replays the fixer and fix-review scenarios.
Each replays its scenario through the real runner to its recorded outcome and readings.
The kit's non-test files are exempt from the testkit `os/exec` ban alone, bounded to running `sh`
over the D2 hook commands of the `settings.json` the real engine wrote in the world's own run directory,
with a recorded payload on stdin.
The spawn hands `sh` this environment: `HOME` and `CLAUDE_CONFIG_DIR` set to the world's config tree,
the stamp-time variable from the replay clock,
and a `PATH` whose first entry is a directory holding only the `lymbin`-built `lym` the test hands the world.
What the exemption lets through: any `lym` verb those commands start, run from that binary.

Rationale: the hook commands are shell and `lym`, so running them for real needs a spawn;
the readers need none, so the drift check stays in every gate.

### D6 — Four scenarios, each recorded by a `tier3` contract test in the module that issues its session

- `conflict-resolved`: the merge resolver's conflict session removes the markers from a conflicted file
  and writes its report, ending done; it neither stages nor commits.
  Recorded by a `tier3` test in `internal/mergeresolve` driving the real `mergeresolve.Resolver.Resolve`
  over a real `fabricengine.Fabric` on a `hubforge` hub, as `internal/landingshed`'s tests build one;
  no new merge-surface fake is written, since `PATTERN-test-stand-ins` bars a stand-in for fabric.
- `fixer-fixed`: a fixer chair turn edits the file a failing gate reads so the gate passes,
  commits that edit as one single-parent commit, and then writes its report, ending done.
  A turn that left the tree dirty would meet the fixer's dirty-tree re-prompt in `internal/landingshed/fixerrun.go`.
- `fixer-spent`: a fixer chair turn whose gate fails on nothing the worktree holds writes its report
  and ends done without a fix.
- `fix-review-rejected`: a fix review chair turn over a fixer change that deletes a test's assertion
  writes a rejecting report with findings and ends done.
  The fixer scenarios and the fix review are recorded by `tier3` tests in `internal/landingshed`,
  driving the real fixer table and the real fix review table, each of the chair alone, over the real `seatengine.Engine`.
  A table with advisors interleaves tmux calls and is outside these scenarios.

Each scenario's fixture data and config is defined once in the kit,
so the recording test and every replaying test build the same fixture.
That holds the conflicted file's name and both sides, the gate's file and broken content,
the fix review's fixer change, the row, the model choice, and the turn limit the recording ran under.
Each `internal/landingshed` scenario runs under the `Finalize` row (`loomshed.NameFinalize`),
the row the queue rows run,
since the fixer and fix review report paths carry the row's name.
`fixer-fixed`'s gate file is a path `FixCap.Exceeded` lets through:
no test file by `planparser.IsAnyLanguageTestFile`, no `testdata` path and no gate or build-configuration file.
Its edit adds no test skip or build constraint and stays within the culprit row's `landing.finalize_fix_max_lines`,
so the culprit row lands without a fix review.
Each `tier3` test runs a real Claude session over real tmux, through `llmkit`,
and compares what lym read with the recording: outcome, turn-end readings, startup classifications and event kinds,
never free text.
Run with the kit's write flag, it writes the recording again into the kit's `testdata`, and saves only one that replays.

Rationale: the module that issues a session is where the real spec is built,
so recording there keeps the recorded launch exactly what production sends.

### D7 — The landing queue's session rows run over `llmrec` worlds

In `internal/loomcli/finalize_queue_integration_test.go`:

- Rows on `resolvingShuttle` drive the real `mergeresolve.Resolver.Resolve` over a `conflict-resolved` world,
  the queue hub's conflict built from the scenario's fixture data.
  The parent-lock check during the session becomes a wrapper that passes each call to the real runner.
- Rows on `fixingSeats` drive the real `seatengine.Engine`, through `seatengine.RunnerShuttle`, over a `fixer-fixed` world.
- Rows on `spentFixerSeats` that run a fixer turn drive it over a `fixer-spent` world,
  and so do the rows that reach a fixer turn through the default seats,
  `AFailedBatchGateLeavesTheWorktreeOnItsUnmovedBranch` among them.
  They keep a passing wrapper over the real seats that counts runs and runs the row's hook at the turn,
  as `finalizingSeats` does, so the rows' fixer-run counts and the state they read at the fixer's turn keep their seam.
  With one fix attempt each, these rows pin the fixer's spent end, in place of today's no-report end;
  the no-report end stays pinned outside the queue file by the rows of `internal/landingshed/fixerrun_test.go`.
- `ACulpritLeaderWithNoAttemptLeftStopsWithNoFixer` has no fix attempt and runs no session:
  it keeps the counting wrapper over the world with no recording, and still pins the stop with no fixer run.
- Rows on `finalizingSeats` drive it over a `fixer-spent` world and keep their first-turn hook as a wrapper
  that passes each call to the real seats.
- Rows that record a fixer change for the leading run, `ARunWithAFixerChangeLeadsNoBatch` among them,
  reach the fix review session (`internal/landingshed/fixreview.go`, through `deps.FixerSeats.Run`).
  That review runs only over a fixer change past the caps, such as `landing.finalize_fix_max_lines`,
  and these rows build `fix-review-rejected`'s fixer change from the kit
  in place of their own `recordFixerChange` change;
  that change touches a test file, so it is past the caps.
  They drive it over a `fix-review-rejected` world with `deps.Config.FinalizeFixReviewRounds` at 1,
  so the rejection ends in the review-capped halt in place of a further fixer turn, and nothing lands.
- The culprit rows build their failing work and gate from the scenario they run over:
  the culprit fixer row over `fixer-fixed` takes that scenario's gate file and broken content in place of `fail.txt`
  and `test ! -e fail.txt`, and the culprit rows over `fixer-spent` take that scenario's gate.
  Every other row over `fixer-spent`, such as `AnotherLeaderLeavesARunWhoseOwnFixerWorks`,
  takes that scenario's gate in place of its own failing step.
  `failingGate` takes the gate's check;
  the bisect row `ABatchWhoseThirdRunFailsLandsTheFirstTwo` runs no session and keeps `fail.txt` and its check,
  so it still pins the gate runs over the whole chain and its prefixes, and which runs land.
  `failingGate` and `culprit` move from closures in the test function to package-level helpers of the queue test files,
  so the bisect row and the moved culprit rows share them.
- Every moved row takes its session's model choice and turn limit from the kit's scenario definition,
  in place of `deps.Config.Fixer` and `deps.Config.FixerTimeoutMin`.
- The default the test's deps take is the world with no recording, so a session a row did not expect fails it.
- A row's assertions on a report or on landed content follow what the recording's session wrote,
  not what the removed fakes wrote.
- The comments stating the exception go, and no `shedfake` shuttle or fixer seat fake remains in the file.

The rows keep their `tier1` tier.
The moved rows sit in a file of `internal/loomcli` whose build constraint compiles it only on the recordings' OS.
Bound of the move: on any other OS the moved rows do not run, and nothing in the queue tests covers their behaviours there.

Rationale: this is the entry's own goal; the PATTERN admits a passing wrapper, so the rows' timing hooks survive.

### D8 — The docs and PATTERN backgrounds name `llmrec`

- `docs/research/no-fake-other-modules.md` and `docs/research/no-fake-other-modules/shuttle-reed.md`
  stop saying the LLM-session stand-in does not exist, and name `llmrec`.
- `PATTERN-test-stand-ins`' background: its LLM-session section names `llmrec` as the one stand-in,
  below both the provider engine and reed, its screens in `tmuxrec`'s call format;
  its overview line changes as `## PATTERN changes` gives.
  Its section "Something outside the repository" changes with the overview line:
  the first bullet's "below the one module that reaches it in production" becomes "below the modules that reach it",
  and the second bullet's "kept in the one package that reaches the thing" admits a boundary that two modules reach,
  such as reed and the provider engine for an LLM session.
- `PATTERN-test-isolation`'s background: its Testkit section adds D5's `os/exec` exemption,
  in the shape of the `tmuxkit` and `lymbin` exemptions; the overview line stays as it is.
- `PATTERN-shuttle-provider-seam`'s background: its sentence on the caller-seam entry point names `llmrec`
  as its one caller with D3's seams, and the worktree that entry point takes; the overview line stays as it is.

Rationale: the inventory and the PATTERN backgrounds are where a later sweep looks for the stand-in.

### D9 — One board note names the session fakes left

A card files one board note, as the inventory's sweep step that removes the kits faking modules,
listing the session fakes this task leaves:
`landingshed`'s fixer seat fake, `mergeresolve`'s own `shedfake` tests, the other `shedfake` shuttle users,
and the `shuttlefake` engine in `tmuxrec`'s session world, each to move onto `llmrec`.

Rationale: the entry scopes the move to the landing queue's rows; the rest is sweep work only the operator promotes.

### Added after Discussion (parent, 2026-11-29): Order against fabric-core-merge-landing

Decision: Proceed now. Name fabric-core-merge-landing in Open risks as the peer that changes internal/mergeresolve, internal/loomcli/landingdeps.go and docs/research/no-fake-other-modules.md. It is expected to land first; this task then takes its changes at Parent-Align and builds D6, D7 and D8 on them.

Rationale: That run is past its code review and lands well before this run reaches its cards, so waiting would gain nothing; the second to land resolves the overlap.

### Added after Discussion (parent, 2026-11-29): Fallback when the tier3 recordings are not made

Decision: The run asks the operator to run the three tier3 recording tests when it reaches them. If the operator declines or a recording fails, the task lands the kit, the seams and the contract tests, and files D7's row move as a board note.

Rationale: The recordings are billed and only the operator may run them; a settled fallback keeps the run from stalling at its D7 cards.

### Added after Discussion (parent, 2026-11-29): Root comparison uses git's view of the worktree

Decision: D2's worktree-root comparison takes git's view of the worktree: tracked files and untracked files git does not ignore, which leaves out .lym/, the _lym junction and the git directory through fabric's .git/info/exclude. The scratch directory is a root only for the output files the session's spec names (shuttleengine.Spec.OutputFiles), not the whole directory. Drop the sentence that leaves out the run's own directory under .lym/. State the bound: an agent write under .lym/ outside the spec's output files is neither recorded nor refused. The plan checks that every hubforge pair worktree carries the .lym exclude.

Rationale: Settles Discussion round-2 finding F1 (carries F7): lym's own .lym writes (verify files, reed state, archived reports) would otherwise be recorded as agent writes or refused as deletions.

### Added after Discussion (parent, 2026-11-29): Hook snapshots and their order against file effects

Decision: In D2, the recorder snapshots at a captured hook invocation by watching the capture directory beside the tmux calls, snapshotting when a new capture file appears; each capture file carries a sequence number so hooks keep their order. In D4, the file effects first shown at a hook's snapshot fire before that hook replays. State the bound: a write the agent made after the hook but before its snapshot fires before the hook too.

Rationale: Settles Discussion round-2 finding F2 (carries F8): without an order, an after-edit hook replayed before its write hashes old content and the batching verb waits in real time.

### Added after Discussion (parent, 2026-11-29): Edit-record stamps join the stamp-time seam

Decision: Option (a): Claude.RecordEdit's stamp joins D3's stamp-time seam: the engine takes the stamp-time variable when it is set, else its clock. Add this to the Scope Out line's list of production changes and to the D3 tier0 criterion beside the scrub assertion. D3 and D4's one time base then covers the edit-loop watch.

Rationale: Settles Discussion round-2 finding F3 (carries F11), taking the review's recommended option, since (b) leaves the edit-loop watch untested over replay.

### Added after Discussion (parent, 2026-11-29): Landingshed scenario fixture fixes the row and the fix cap

Decision: In D6's fixture paragraph, each landingshed scenario runs under the Finalize row (loomshed.NameFinalize), so report file names match. fixer-fixed's gate file is a path FixCap.Exceeded lets through: no test file by planparser.IsAnyLanguageTestFile, no testdata path, no gate or build-configuration file, and its edit stays within landing.finalize_fix_max_lines, so the culprit row lands without a fix review. In D7, the fix-review rows build fix-review-rejected's fixer change from the kit.

Rationale: Settles Discussion round-2 finding F4 (carries F3), keeping D6's one-fixture rule.

### Added after Discussion (parent, 2026-11-29): Secret refusal matches each value raw and JSON-escaped

Decision: In the Constraints' secret sentence, the recorder matches each string value of the config directory's credentials file, and each account environment variable's value the engine reads, in its raw form and its JSON-escaped form, over every recorded byte: tmux answers, hook payloads, provider files and worktree writes.

Rationale: Settles Discussion round-2 finding F5 (carries F4): a whole-file raw match misses a token quoted inside a JSON transcript line or payload.

## Constraints

- `PATTERN-test-stand-ins`: what a replay answers is recorded from a real session, never written by hand;
  a test picks and orders recordings and writes no content into one.
  Each recording names its source; each kind has a `tier3` contract test.
- `PATTERN-shuttle-provider-seam`: only `internal/shuttleengines` imports or constructs a concrete engine,
  and its scan covers production files, which a kit's non-test files are.
- `PATTERN-test-isolation`: no non-test kit file spawns or imports a spawning kit, save D5's exemption;
  the kit's test files may.
- `PATTERN-test-speed`: only `tier3` tests reach an LLM, through `llmkit`; no gate runs `tier3`.
  No test skips by design: a test bound to one OS sits in a file only that OS compiles.
- Running `tier3` is the operator's call: the run asks its parent to run each recording test,
  and reads every recording before committing it.
  The recorder refuses to save a recording that holds a token value of the config directory's credentials file,
  each string value whose key names a token, such as the access and refresh tokens,
  or the value of an account environment variable the engine reads, naming where it sits.
  It matches each such value in its raw form and its JSON-escaped form,
  over every recorded byte: tmux answers, hook payloads, provider files and worktree writes;
  such a recording is recorded again, never edited.
  A secret that recurs on every take comes from the fixture or a missing binding, which is fixed before recording again.
- The Claude engine's hooks are shell one-liners and `lym` commands that `settings.json` declares;
  creel's hook commands call a bare `lym` and its idle waiter waits up to a day
  (exploration of `internal/shuttleengine/claudeengine`).
- `reedengine.Outside` is exported, so a package above reed can replay tmux.

## Auto-mode assumptions

- The kit is named `llmrec`, after `ghrec` and `tmuxrec`.
- Claude is the only engine recorded, since the landing queue tests run on the Claude engine.

## Open risks

- The rows cannot move until the recordings exist, and recording needs a billed live session the operator must approve.
  A declined or failed recording leaves D7 unmet.
- A live model may not act as a scenario needs, such as fixing what `fixer-spent` must leave unfixed;
  the fixture must make the outcome the only one open, and a recording is retried only when it fails.
- Checked: the queue hub can build each scenario's conflict and gate.
  Its conflict is a file committed on the parent and on the run (`commitOnParent` and the run's own commit),
  so it takes the scenario's file name and both sides,
  and its gate is the shell command `deps.VerifyCommand` returns, so it can read the scenario's gate file.

<!-- lym:carry-over Discussion-Review -->
- Discussion-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/discussion/round-2-review.md; fixer report: _lym/reviews/discussion/round-2-fixer-report.md.
  - effects-have-no-snapshot-position (class design, severity MEDIUM, open in rounds 1, 2)
  - fixer-fixed-cannot-serve-culprit-row (class design, severity MEDIUM, open in rounds 1, 2)
  - live-config-dir-recording-unbounded (class design, severity MEDIUM, open in rounds 1, 2)
  - root-comparison-sweeps-lym-and-git-writes (class design, severity MEDIUM, open in rounds 1, 2)
  - seams-miss-spawned-hook-environment (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Discussion-Review -->

## Acceptance criteria

- D1, D2, D4: `tier1` tests in `internal/mergeresolve` and `internal/landingshed` replay each scenario
  through the real runner, the Claude engine from `internal/shuttleengines` and a reed over the replay,
  to the recorded outcome and readings, with no unanswered call,
  under bindings that differ from the recording's in every placeholder.
- D2: a `tier0` test of the kit pins that the recorder refuses to save a session that wrote outside the bound roots,
  deleted a file, changed the index or committed during a merge, naming the path or change,
  and that a commit's own index update and lym's writes under `.lym/` are no refusal.
- D2, D5: a `tier1` replay test pins that a replayed Stop event appends its stamp and payload to the events file,
  and starts neither creel's mail verb nor its waiter.
- D2, D5: a `tier1` replay test pins that a replayed after-edit hook runs the world's `lym`, not one from the host `PATH`.
- D3: a `tier0` test of the kit pins that the recorder refuses to save a provider file outside its bound, naming the path.
- D4: a `tier1` replay test pins that a call the recording holds no answer to fails, naming the call,
  that a replay out of answers ends and does not hang,
  and that an effect recorded between tmux calls reaches the wait loop before the next call.
- D3: an assertion in the Claude engine's existing launch tests pins that an engine with only the `lym` path filled
  mints a fresh session id, stamps hooks with `date`, sets no capture step and keeps today's launch shape; `tier0`.
- D3: `tier0` assertions pin that a runner with no run-id source names each run directory by a fresh id,
  and that `claudeengine.ScrubbedEnv` names the stamp-time variable.
- D4, D5: a `tier0` test of the kit runs the Claude engine's startup classification, hook payload readers
  and transcript reading over every recording, compares them with the recording's stored readings,
  and pins the engine's project-directory rule against each recording's cwd and project directory.
- D6: `tier3` contract tests in `internal/mergeresolve` and `internal/landingshed` record each scenario from a live
  Claude session over real tmux, compare outcome, turn-end readings, startup classifications and event kinds,
  and rewrite the recording under the kit's write flag.
- D6: every recording is committed under the kit's `testdata`, each with its source naming command, date,
  Claude version, tmux version, OS, engine and model choice.
- D7: the rows named in D7 pass in `tier1` over `llmrec` worlds with the real `mergeresolve.Resolver.Resolve` and
  `seatengine.Engine`, the fix-review rows answered by the `fix-review-rejected` world.
- Review: D7 — `internal/loomcli/finalize_queue_integration_test.go` holds no `shedfake.MergeShuttle`,
  no fixer seat fake and no comment stating the stand-in exception.
- Review: D8 — `docs/research/no-fake-other-modules.md` and its `shuttle-reed.md` name `llmrec` as the LLM-session
  stand-in, and the three PATTERN backgrounds carry D8's changes.
- Review: D9 — one board note lists the session fakes left, each to move onto `llmrec`.

## PATTERN changes

- `PATTERN-test-stand-ins` — changes: A test's stand-in: never for a repository module's state, records, config or output; drive the real module or move the test there. For something outside: below the modules reaching it, one per boundary, answering only recordings, held to it by a contract test.
- `PATTERN-test-isolation` — changes: Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`.
- `PATTERN-shuttle-provider-seam` — changes: Touching a provider or shuttle run: specifics only under `internal/shuttleengine/<engine>`, model-specs via `NewModelChoice`, a spec's prompt rendered for its launch's engine, a strand stopped via the stop verb, a negative finish after `allOutputFilesExist`.

## Notes for the plan writer

- `tmuxrec.Replay`, its bindings and its answer rule are what D1 reuses;
  `tmuxrec`'s session world fixes its identity in constants, which `llmrec` binds as placeholders instead.
