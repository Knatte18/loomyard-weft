# Card 9 — llmrec-world

**Create:**
- `plan:internal/testkit/llmrec#World` -> `type World struct`
- `plan:internal/testkit/llmrec#WorldOptions` -> `type WorldOptions struct`
- `plan:internal/testkit/llmrec#Committer` -> `type Committer func(message string, paths []string) error`
- `plan:internal/testkit/llmrec#NewWorld` -> `func NewWorld(t testing.TB, rec Recording, opts WorldOptions) *World`
- `plan:internal/testkit/llmrec#NewRecordingWorld` -> `func NewRecordingWorld(t testing.TB, rec *Recorder, opts WorldOptions) *World`
- `plan:internal/testkit/llmrec#NewNoRecordingWorld` -> `func NewNoRecordingWorld(t testing.TB, opts WorldOptions) *World`
- `plan:internal/testkit/llmrec#World.Unanswered` -> `func (w *World) Unanswered() []string`
- `plan:internal/testkit/llmrec#World.Remaining` -> `func (w *World) Remaining() []string`
- `plan:internal/testkit/llmrec#World.Spawned` -> `func (w *World) Spawned() []string`
- `plan:internal/testkit/llmrec#World.Fired` -> `func (w *World) Fired() []FiredEffect`
- `plan:internal/testkit/llmrec#World.Notices` -> `func (w *World) Notices() []string`
- `plan:internal/testkit/llmrec#FiredEffect` -> `type FiredEffect struct`
- `plan:internal/testkit/llmrec#replayClock` -> `type replayClock struct`
- `plan:internal/testkit/llmrec#WriteDir` -> `func WriteDir() string`
- `plan:internal/testkit/llmrec#TestNoRecordingWorld_FailsTheFirstCallNamingIt` -> `func TestNoRecordingWorld_FailsTheFirstCallNamingIt(t *testing.T)`

**Edit:**
- `internal/testkit#TestEnforcement_TestkitInvariant`
- `internal/testkit/doc.go`
- `internal/testkit/llmrec/doc.go`
- `pattern/PATTERN-test-isolation.md`

**Uses:**
- `internal/shuttleengines#NewForWorktreeWithSeams`
- `internal/shuttleengines#ProviderSeams`
- `internal/shuttleengines#EnvScrub`
- `internal/shuttleengines#HookStampTimeEnv`
- `internal/shuttleengines#ReplayHookCommands`
- `internal/shuttleengine#NewRunner`
- `internal/shuttleengine#Runner.SetClock`
- `internal/shuttleengine#Runner.SetNotifier`
- `internal/shuttleengine#Runner.SetRunIDSource`
- `internal/reedengine#NewOver`
- `internal/testkit/tmuxrec#NewReplay`
- `internal/testkit/tmuxrec#Replay.Outside`
- `internal/testkit/tmuxrec#Replay.Next`
- `internal/testkit/tmuxrec#Replay.Unanswered`
- `internal/testkit/tmuxrec#Replay.Remaining`
- `internal/testkit/llmrec#Recorder.Outside`
- `internal/testkit/llmrec#Recorder.SessionIDSource`
- `internal/testkit/llmrec#DeriveBindings`

**Intent:** The worlds of D1, D4 and D5: a replay world, a recording world and a world with no recording, each a real `shuttleengine.Runner` over the real engine set and a real reed.

Every world:
- `WorldOptions` names the anchor, worktree root and scratch directory, the `configengine.Dirs` and `shuttleengine.Worktree` the location gives (as `fabricengine.ConfigDirs` and `hubgeom.EngineWorktree` give production), the shuttle config, the reed config and geometry, the `lym` binary the test hands it (a `lymbin` build, or a wrapper the test writes around one), the `Committer`, the bindings of the test's own values, `OnCall`, and `ExpectUnanswered`.
  `OnCall` is called with each tmux call's index before the replay matches it, so before the effects that call's passing fires; a test reads there what reached the run while the replay stood short of that call.
  `ExpectUnanswered`, for a test that cuts a recording, leaves `Unanswered` to the test instead of failing it at cleanup.
- The world builds its engine set with `shuttleengines.NewForWorktreeWithSeams`, its reed with `reedengine.NewOver` over `shuttleengines.EnvScrub()` and its outside, and its runner with `shuttleengine.NewRunner`.
  The runner's notifier, set through `Runner.SetNotifier`, keeps each line it is handed and posts nothing, and `Notices` lists those lines in order, so the watches that notify, the edit-loop watch among them, run over a replay as they run live, as the parent's added entry on edit-record stamps asks.
  The runner sets no session-end recorder, so no `shuttleengines.RecordReaders` reader is reached (D1).
- The world's bindings are the test's own values completed by `DeriveBindings`, so the project directory and the transcript path in hook payloads bind by the engine's rule.

The replay world, `NewWorld`:
- Its reed answers from `tmuxrec.NewReplay` over the recording's calls under the world's bindings; a call the recording holds no answer to fails in reed, naming the call, and unless `ExpectUnanswered` is set the world fails the test at cleanup naming each one (D4).
- Its seams take the bound session id and run id (`Runner.SetRunIDSource`), a provider home and config directory under the test's temp tree, process reads answered from the recording's `ProcessRead`s, and the test's `lym` path.
  A process read answers the latest `ProcessRead` at or before the clock's time, and one before the first answers the first, with the recorded pid bound to a pid no kernel hands out.
- Its runner takes a `replayClock` through `Runner.SetClock`: its time starts at a fixed instant, jumps forward to each call's recorded offset as the replay passes the call (read through `Replay.Next`), never back, and each `Sleep`, the send settles and pane probes among them, returns at once and advances the time by its duration.
  The clock implements `shuttleengine.AwakeClock`, its awake time moving with it.
- An effect fires when the replay passes the call it preceded or when the clock reaches its offset, whichever comes first, so an effect the wait loop reads between tmux calls arrives.
  `Fired` lists each fired effect's index, the clock time it fired at, `Replay.Next` then, and whether the clock or a passed call fired it.
  Hooks fire in capture order, and the file effects a hook's snapshot first showed fire before that hook.
  Bound: a write the agent made after the hook but before its snapshot fires before the hook too.
  A provider file is written under the world's config tree and a worktree write under its bound path, each with the recorded content bound; a commit goes to the `Committer`.
  Bound: `conflict-resolved` holds no commit, so the commit path is first replayed by the landingshed part's `fixer-fixed`.
- A hook runs each command `shuttleengines.ReplayHookCommands` returns for its event and bound payload from the `settings.json` the real engine wrote in the world's own run directory, through `sh -c`, with the bound payload on standard input and the worktree root as its working directory.
  The spawn's environment is D5's: `HOME` and `CLAUDE_CONFIG_DIR` set to the world's config tree, the stamp-time variable `shuttleengines.HookStampTimeEnv()` names set to the replay clock's time in RFC 3339 seconds, and a `PATH` whose first entry is a directory holding only the test's `lym`, followed by the test process's `PATH`.
  It also passes through the isolation variables `tmuxkit.Main` sets, `TMPDIR`, `TMUX_TMPDIR`, `GIT_CEILING_DIRECTORIES` and `XDG_STATE_HOME`, as `PATTERN-test-isolation` asks of a subprocess environment built from scratch, and no other variable; `CLAUDE_PROJECT_DIR` is unset, so the commands' `${CLAUDE_PROJECT_DIR:-.}` falls back to the working directory.
  The file that spawns logs each spawn through `internal/logger`, as `cmd/lym/spawnobservability_test.go` and `PATTERN-child-processes` ask, and waits on it.
  Each spawn is bounded by a minute; a command that fails or passes the bound fails the test with `t.Errorf`, naming the command, its exit and its standard output and error, and the replay goes on, so one failed hook shows beside the run's outcome.
  `Spawned` lists the commands run, in order.
  Bound: a creel delivery step calls `lym` only when the strand's mail flag stands, and a world never creates that flag.
- A replay out of answers ends, through reed's failure or the run's deadline on the replay clock, and never hangs.
- `Remaining` lists the recorded changes and effects no call reached, for the test to check.

The recording world, `NewRecordingWorld`: its reed reaches real tmux through the `Recorder`'s outside, its seams take the operator's home and logged-in config directory, the recorder's capture directory and `Recorder.SessionIDSource`, and its runner keeps the real clock and run ids; `Begin` reads the run id from the run directory's name.
Its engine set is the one `shuttleengines.NewForWorktreeWithSeams` returns, unchanged, so the runner holds the Claude engine itself and reads its optional interfaces as production does.

The world with no recording, `NewNoRecordingWorld`: its replay holds no call, so every call is unanswered; it serves a test that expects no session, and it leaves `Unanswered` to that test instead of failing at cleanup.

`WriteDir` returns the value of the kit's `-llmrec.write` flag, the directory a `tier3` test writes its recording into, empty for a run that compares.

The spawn brings the kit's exemption (D5):
`TestEnforcement_TestkitInvariant` exempts `llmrec` from the `os/exec` ban alone, beside `lymbin`, `tmuxkit` and `llmkit`, and keeps every other denied import denied for it.
`internal/testkit/doc.go`'s exempt-kit sentence names `llmrec`, and `pattern/PATTERN-test-isolation.md`'s Testkit list gains an `llmrec` bullet: exempt from the `os/exec` ban alone, bounded to running `sh` over the hook commands the real engine's `settings.json` in the world's own run directory declares, with a recorded payload on stdin, under the environment above.
The pattern's Testkit Enforcement sentence naming two kits that assert beyond `t.Fatalf` on their own setup is rewritten to name a third, `llmrec`'s world, which fails a test at cleanup for each unanswered call and with `t.Errorf` for each failed or overrunning hook spawn.
`llmrec/doc.go` states the same bound and what the exemption lets through: any `lym` verb those commands start, run from the test's binary.
Only test files import `llmrec`, as for every kit.

`TestNoRecordingWorld_FailsTheFirstCallNamingIt` is `tier0` in the kit's internal tests: a no-recording world over `t.TempDir()` trees whose `Runner.Start` of a Claude spec returns an error naming a `tmux` call, and whose `Unanswered` names that call first.
It spawns nothing: the engine's `Prepare` writes files only, and the start fails at reed's first call.
It adds about 0.5 seconds to one `tier0` run.
The replay world's clock, effects and spawn are pinned by card 12's `tier1` replay rows, since no recording exists before that card; the overview's fallback decision names what stays unpinned when card 12 is dropped.

**ImpactSummary:** The testkit guard admits one more kit to the `os/exec` ban's exemption, bounded by the kit's doc and the pattern background; nothing outside the kit calls its new worlds yet.
