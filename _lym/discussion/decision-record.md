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
- The engine seams the recorder and the replay need, reached only through `internal/shuttleengines`.
- Three recorded scenarios: a resolved merge conflict, a fixer turn that fixes, and a fixer turn that fixes nothing.
- `tier3` contract tests that record each scenario again, in the package that issues its session.
- The landing queue rows of `internal/loomcli/finalize_queue_integration_test.go` that use `resolvingShuttle`,
  `spentFixerSeats`, `fixingSeats`, `finalizingSeats` or the default empty `shedfake.MergeShuttle`.
- Doc and PATTERN background updates naming the new stand-in.
- One board note for the session fakes this task leaves.

Out:

- The Codex engine: no Codex recording and no Codex replay.
- Other packages' session fakes, which D9's note names.
- Any change to how a production session launches, types, waits or reads, beyond the unset seams of D3.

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
  Replay runs the commands the run's own `settings.json` declares for that event that read the session:
  the events recording, the activity stamp and the hidden `lym` hook verbs, with the recorded payload on stdin.
  It never runs creel's mail delivery or idle waiter, so no bare `lym` from `PATH` and no day-long wait runs.
- **provider file**: a file the run's session wrote under the provider config directory, such as its transcript
  or its registry entry, with its content as recorded.
- **worktree write**: a file the agent wrote under a bound root (the worktree or the run's scratch directory),
  with its content as it stood after the write.
- **commit**: a single-parent commit the agent made on the worktree's branch, by its message and paths.
  Replay makes it through a committer the test hands the world, since a kit runs no git.

The recorder takes each hook invocation from the capture step of D3, one capture file per invocation,
so concurrent hooks never interleave; it takes provider files from the config directory,
and worktree writes and commits by comparing the bound roots, through a git reader the test hands it.
It refuses to save a recording whose session changed something no kind expresses:
a path outside the bound roots, a deletion, an index change, a commit while a merge is in progress,
or any other ref change.
A shell command the agent ran is never replayed, only its expressible effects.

Rationale: running the run's own hook commands keeps lym's hook glue and verbs real,
so the kit writes no lym format by hand.

### D3 — The engine's session-facing reads take seams, filled only through `shuttleengines`

The Claude engine takes these seams:

- its provider session id source;
- its `lym` path for hook commands;
- its provider home and config directory, for every reader of them in the engine: transcript, registry,
  account environment and config;
- its reads of the provider process: liveness and start time;
- a hook stamp time: the events recording command takes its stamp time from a variable when set, else from `date`;
- a hook capture step, set only while recording, that copies each hook invocation's input to a capture file.

They reach the engine only through an entry point of `internal/shuttleengines` that takes caller seams
and the worktree, as `shuttleengines.NewForWorktree` takes it, so a recorded launch is the one production sends.
`llmrec` alone fills them, with the session id from the recording, a config directory under the test's temp tree,
process reads from the recording, and the `lym` path the test hands the world.
A recording world fills the config directory with the operator's logged-in one and sets the capture step.

Bound: an unset seam keeps today's behaviour, and no production launch path sets one;
`lym shuttle manifest` and the parity test keep filling only the hook runner and sandbox probe.
A pane environment that sets the stamp-time variable forges the stamp times of its own session's events,
which move only that run's wait-loop time terms.

Rationale: without these seams a replay would mint a random session id the recorded launch cannot match,
read the operator's real `~/.claude`, probe pids no process holds, and stamp events in a time the runner does not keep.

### D4 — Replay answers only what was recorded, on one clock the recording drives

Every value lym chose is a placeholder, bound to the replaying test's own value:
the bound directories, reed's session name, the hub shortname, the slug, strand names and guids,
the provider session id and the `lym` path.
They are bound in tmux arguments and standard input, hook payloads, provider files and worktree effect paths alike.
What shapes the launch beyond those values, such as the model, effort, skills and flags, is no placeholder:
each scenario names its config, and the recorder and every replaying test set it through `configengine`.

A tmux call the recording holds no answer to fails in reed, naming the call, and the world fails the test at cleanup.
The world's runner takes a replay clock through `shuttleengine.Runner.SetClock`.
Its time jumps forward to each call's recorded offset as the replay passes the call, never back,
and each sleep returns at once and advances the time by its duration.
An effect fires when the replay passes the call it preceded or when the clock reaches its offset, whichever comes first,
so an effect the wait loop reads between tmux calls still arrives.
Each replayed hook takes its stamp time from the replay clock through D3's stamp-time variable,
so signal times and the runner's clock share one time base.
A replay out of answers ends, through reed's failure or the run's deadline, and never hangs.
The prompt file's content is not matched: the pane receives only the launch pointer line, whose paths are placeholders.
A recording's source names the command, date, Claude version, tmux version, OS, engine and model choice.
The world skips on an OS other than the recording's, as `tmuxrec.PlaySession` does.
`Remaining` lists effects no call reached, for the test to check.

Bound: a prompt stencil change goes unseen by replay until the scenario is recorded again.

Rationale: matching what lym sends keeps the stand-in honest about lym's side;
one clock keeps the runner's time terms where they stood when recorded.

### D5 — Replay worlds run in `tier1`; the readers run over every recording in `tier0`

Replay spawns the run's hook commands and the `lym` they call, so a replay world is `tier1`, with a `lymbin`-built `lym`.
The kit's `tier0` test runs the Claude engine's readers over every recording without spawning:
the startup classification of each recorded screen, the events read from the recorded hook payloads,
and the transcript reading, each compared with the readings the recording stores.
The kit's `tier1` test replays every scenario through the real runner to its recorded outcome and readings.
The kit's non-test files are exempt from the testkit `os/exec` ban alone, bounded to running `sh`
over the D2 hook commands of the `settings.json` the real engine wrote in the world's own run directory,
with a recorded payload on stdin.

Rationale: the hook commands are shell and `lym`, so running them for real needs a spawn;
the readers need none, so the drift check stays in every gate.

### D6 — Three scenarios, each recorded by a `tier3` contract test in the module that issues its session

- `conflict-resolved`: the merge resolver's conflict session removes the markers from a conflicted file
  and writes its report, ending done; it neither stages nor commits.
  Recorded by a `tier3` test in `internal/mergeresolve` driving the real `mergeresolve.Resolver.Resolve`.
- `fixer-fixed`: a fixer chair turn edits the file a failing gate reads so the gate passes,
  and writes its report, ending done.
- `fixer-spent`: a fixer chair turn whose gate fails on nothing the worktree holds writes its report
  and ends done without a fix.
  Both fixer scenarios are recorded by a `tier3` test in `internal/landingshed` driving the real fixer table,
  of the chair alone, over the real `seatengine.Engine`.
  A table with advisors interleaves tmux calls and is outside these scenarios.

Each scenario's fixture data and config, such as the conflicted file's name and both sides,
the gate's file and broken content, and the model choice, is defined once in the kit,
so the recording test and every replaying test build the same fixture.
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
- Rows on `spentFixerSeats` drive it over a `fixer-spent` world.
- Rows on `finalizingSeats` keep their first-turn hook as a wrapper that passes each call to the real seats.
- The default the test's deps take is the world with no recording, so a session a row did not expect fails it.
- A row's assertions on a report or on landed content follow what the recording's session wrote,
  not what the removed fakes wrote.
- The comments stating the exception go, and no `shedfake` shuttle or fixer seat fake remains in the file.

The rows keep their `tier1` tier, and skip on an OS other than the recordings'.

Rationale: this is the entry's own goal; the PATTERN admits a passing wrapper, so the rows' timing hooks survive.

### D8 — The docs and PATTERN backgrounds name `llmrec`

- `docs/research/no-fake-other-modules.md` and `docs/research/no-fake-other-modules/shuttle-reed.md`
  stop saying the LLM-session stand-in does not exist, and name `llmrec`.
- `PATTERN-test-stand-ins`' background: its LLM-session section names `llmrec` as the one stand-in,
  below both the provider engine and reed, its screens in `tmuxrec`'s call format;
  its overview line changes as `## PATTERN changes` gives.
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

## Constraints

- `PATTERN-test-stand-ins`: what a replay answers is recorded from a real session, never written by hand;
  a test picks and orders recordings and writes no content into one.
  Each recording names its source; each kind has a `tier3` contract test.
- `PATTERN-shuttle-provider-seam`: only `internal/shuttleengines` imports or constructs a concrete engine,
  and its scan covers production files, which a kit's non-test files are.
- `PATTERN-test-isolation`: no non-test kit file spawns or imports a spawning kit, save D5's exemption;
  the kit's test files may.
- `PATTERN-test-speed`: only `tier3` tests reach an LLM, through `llmkit`; no gate runs `tier3`.
- Running `tier3` is the operator's call: the run asks its parent to run each recording test,
  and reads every recording before committing it, stripping anything secret.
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
- The scenarios' fixture data must fit both the issuing module's test fixture and the queue hub's;
  a queue hub that cannot build the scenario's conflict or gate makes D7's rows unreplayable.

## Acceptance criteria

- D1, D2, D4: a `tier1` test of the kit replays every scenario through the real runner, the Claude engine from
  `internal/shuttleengines` and a reed over the replay, to the recorded outcome and readings, with no unanswered call,
  under bindings that differ from the recording's in every placeholder.
- D2: a `tier0` test of the kit pins that the recorder refuses to save a session that wrote outside the bound roots,
  deleted a file, changed the index or committed during a merge, naming the path or change.
- D2, D5: the `tier1` replay test pins that a replayed Stop event runs the events recording and never creel's commands.
- D4: a `tier1` test of the kit pins that a call the recording holds no answer to fails, naming the call,
  that a replay out of answers ends and does not hang,
  and that an effect recorded between tmux calls reaches the wait loop before the next call.
- D3: an assertion in the Claude engine's existing launch tests pins that an engine with only the `lym` path filled
  mints a fresh session id, stamps hooks with `date`, sets no capture step and keeps today's launch shape; `tier0`.
- D5: a `tier0` test of the kit runs the Claude engine's startup classification, events reading and transcript reading
  over every recording and compares them with the recording's stored readings.
- D6: `tier3` contract tests in `internal/mergeresolve` and `internal/landingshed` record each scenario from a live
  Claude session over real tmux, compare outcome, turn-end readings, startup classifications and event kinds,
  and rewrite the recording under the kit's write flag.
- D6: the three recordings are committed under the kit's `testdata`, each with its source naming command, date,
  Claude version, tmux version, OS, engine and model choice.
- D7: the rows named in D7 pass in `tier1` over `llmrec` worlds with the real `mergeresolve.Resolver.Resolve` and
  `seatengine.Engine`.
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
