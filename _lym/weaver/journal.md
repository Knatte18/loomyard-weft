## Batch 01-farmwire-run-protocol, attempt 1

New run messages are in internal/farmwire/runmessages.go; NewRunWriter is in runwriter.go.
SocketMessage.Kind is a FrameType (no separate kind constants); its payload fields are the pointers LeaseRequest,
LeaseAnswer, RunRequest, RunResult, QueueReport, plus Data for raw output or tree bytes.
RunRequest carries the guard settings as flat fields; SamplePeriod and PipeWaitDelay are time.Duration,
BusyQuitSeconds, TimeoutSeconds and GraceSeconds are ints, MemoryQuitBytes is int64, InfoExclude and ExcludesFile are []string.
LeaseAnswer.Refusal for short free space is free text saying busy; no constant exists for it.
farmwire has its own GuardKill (stdlib-only package), so convert from gaterun.GuardKill.
A new field on any farmwire message must be added to TestDecodePairing's FieldNames rows.

Reads:
- `internal/farmwire/runmessages.go`: LeaseRequest, LeaseAnswer, TierCommand, RunRequest, GuardKill, RunResult, QueueHolder, QueueReport, SocketMessage
- `internal/farmwire/messages.go`: ProtocolVersion, frame type constants 1-12, frozen messages
- `internal/farmwire/mux.go`: RunBufferBytes and Mux Register, Unregister, Serve
- `internal/gaterun/command.go` lines 14-75: gaterun's Command, Guards and Outcome types
- `internal/gaterun/stops.go` lines 12-50: Stops and its guard-stop helpers

## Batch 02-gitrepo-tree-stream, attempt 1

The card gate key runs tier0 only; run new tier1 tests with `lym gate test --tier 1 <pkg>`. cmd/lym's git boundary guards are not in the card key either.
gaterun.RunAttempt(ctx, Attempt, output) is in internal/gaterun/attempt.go. Command.Env must be the whole environment; RunAttempt sets Command.Tier, Command.Output and Guards.Stderr.
AttemptResult carries Refusal, Started, ExitCode, Stops, TimedOut, StrayLine, PrebuildSeconds, CommandSeconds; convert Stops to farmwire.RunResult (GuardKills, ProcessCap, MemoryCap). Memory guard lines are already in output; the MemoryCap line is not.
RunAttempt's Root must be the unpacked tree and BuildRoot the directory whose cmd/lym is built (empty builds nothing); pass buildvcs.StampFlags(identity) as BuildFlags.
attemptExitCode in attempt.go repeats gatecli's tierExitCodeOf and crashSignals set, since card 4's targets did not cover moving them; change both together.
A command env naming XDG_RUNTIME_DIR or DBUS_SESSION_BUS_ADDRESS starts under systemd-run, which turns `$$` in the line into `$`. A farm run's command env must name neither; attempt tests strip both. Local tiers have the same rewrite today (out of scope here).
Repo.InitEmpty takes one slice: the caller joins ExcludePatterns' info and global lines. Repo.WriteWorktreeTar writes only regular files (0644 or 0755) and symlinks, with no directory entries, so the unpacker creates parent directories itself.

Reads:
- `internal/gitrepo/treestream.go`: WriteWorktreeTar, ExcludePatterns, InitEmpty
- `internal/gaterun/attempt.go`: Attempt, AttemptResult, RunAttempt
- `internal/gaterun/command.go` lines 14-75: Command, Guards, Outcome
- `internal/buildvcs/buildvcs.go`: Identity, Running, StampFlags
- `internal/gatecli/tierrun.go` lines 564-675: runInvocations, the local attempt's prebuild, guards and command loop
- `internal/farmwire/runmessages.go`: RunRequest, TierCommand, GuardKill, RunResult
