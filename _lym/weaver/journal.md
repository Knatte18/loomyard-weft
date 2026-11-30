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
