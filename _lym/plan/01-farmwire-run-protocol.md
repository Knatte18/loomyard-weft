# Card 1 — farmwire-run-protocol

**Create:**
- `plan:internal/farmwire#FrameLeaseRequest` -> `const FrameLeaseRequest FrameType = 8`
- `plan:internal/farmwire#FrameLeaseAnswer` -> `const FrameLeaseAnswer FrameType = 9`
- `plan:internal/farmwire#FrameRunCancel` -> `const FrameRunCancel FrameType = 10`
- `plan:internal/farmwire#FrameQueueReport` -> `const FrameQueueReport FrameType = 11`
- `plan:internal/farmwire#FrameRunStart` -> `const FrameRunStart FrameType = 12`
- `plan:internal/farmwire#RunBufferBytes` -> `const RunBufferBytes = 8 << 20`
- `plan:internal/farmwire#LeaseRequest` -> `type LeaseRequest struct`
- `plan:internal/farmwire#LeaseAnswer` -> `type LeaseAnswer struct`
- `plan:internal/farmwire#TierCommand` -> `type TierCommand struct`
- `plan:internal/farmwire#RunRequest` -> `type RunRequest struct`
- `plan:internal/farmwire#GuardKill` -> `type GuardKill struct`
- `plan:internal/farmwire#RunResult` -> `type RunResult struct`
- `plan:internal/farmwire#QueueHolder` -> `type QueueHolder struct`
- `plan:internal/farmwire#QueueReport` -> `type QueueReport struct`
- `plan:internal/farmwire#SocketMessage` -> `type SocketMessage struct`
- `plan:internal/farmwire#NewRunWriter` -> `func NewRunWriter(conn *Conn, runID uint32) io.Writer`
- `plan:internal/farmwire#Mux.Unregister` -> `func (m *Mux) Unregister(runID uint32)`
- `plan:internal/farmwire_test#TestRunWriter` -> `func TestRunWriter(t *testing.T)`

**Edit:**
- `internal/farmwire#ProtocolVersion`
- `internal/farmwire_test#TestDecodePairing`
- `internal/farmwire_test#TestMux`

**Extends:**
- `internal/farmwire/doc.go`

**Uses:**
- `internal/farmwire_test#connect`

**Intent:**
The protocol past the frozen handshake grows the messages a tier run needs (D3, D12, D14), and `ProtocolVersion` becomes 2, so a listener and a gate call of different builds tell each other apart (D4).
The frozen part (handshake, frame layout, frame types 1 to 7, `Hello`, `Candidates`, `UpdateRequest`, `UpdateChunk`, `Pairing`, `Handoff`) stays as it is.

New frame types, whose numbers never change: `FrameLeaseRequest` 8 and `FrameRunCancel` 10 go from caller to farm, `FrameLeaseAnswer` 9 and `FrameQueueReport` 11 from farm to caller, and `FrameRunStart` 12 from caller to farm.
Every run frame carries the run id the caller picked in its `LeaseRequest`.
A lease request, answer, cancel and run start are control frames, which `Mux.Serve` hands to its control receiver; data and end frames keep going to the run's registered receiver.

Messages, as JSON with fixed field names:
- `LeaseRequest`: run id, slot count (0 for every slot), priority as the caller's `gateslot.Priority` number, the expected run seconds (0 when the caller knows none), and the caller's worktree and tier label for the farm's queue report.
- `LeaseAnswer`: run id, whether it is granted, the granted slots, the farm's machine name, the absolute path of the run's `tree` directory on the farm (D10: the slot grant returns it), and the reason of a refusal; a refusal for short free space says busy.
- `TierCommand`: one rendered shell line, its directory and its environment entries; a tier with a `memory_mb` cap stays local (card 12), so no memory cap travels to the farm.
- `RunRequest`: the tier label, the commands in order, the guard settings (`gate.busy_quit_sec` as seconds, `gate.memory_quit_mb` as bytes, the sample period, watching and memory-guarding flags, the pipe wait delay), the timeout and the grace in seconds, the prebuild settings (whether to prebuild, the `-p` parallel, the caller's revision and modified flag), and the worktree's `info/exclude` and `core.excludesFile` patterns.
- `GuardKill`: one memory guard kill line and its slice-pressure flag.
- `RunResult`: whether the commands started, the exit code, the guard kills, the process-cap line, the memory-cap line of a kill at the runner's own carried cap, whether the runner's timeout fired, the stray-file line, the low-free-space flag (D12's 256 MB), a refusal for a run that could not start, and timings (unpack, prebuild and command seconds).
- `QueueHolder` and `QueueReport`: the farm's slot count, and per holder or queued request its run id, worktree, tier, priority, start or arrival time, slots and expected seconds; this is the queue report farm-chooser reads.
- `SocketMessage`: the envelope of the listener's unix socket, a kind plus one optional payload of the messages above, raw output or tree bytes, and the protocol version, which every message a gate call sends carries.

`RunBufferBytes` is the 8 MiB a listener buffers per run (D3).
`NewRunWriter` returns a writer whose each write goes out as `FrameRunData` frames of at most `MaxFrameBytes` body each, so neither end ever sends a frame over the cap.
`Mux.Unregister` forgets a run's receiver, so a run's late frames go to the control receiver, which drops them.

`TestDecodePairing`'s `FrameTypeValues` subtest gains the five new types with values 8 to 12, and its `FieldNames` subtest gains a row per new message; each new message struct also gains a `//lym:seam internal/farmwire#<Type>` line above `TestDecodePairing`.
`TestMux` gains a row: after `Unregister`, a run's data frame reaches the control receiver.
`TestRunWriter` is tier0 and checks that a write of `2*MaxFrameBytes+1` bytes arrives as three frames of the run id whose bodies join to the written bytes, over the `net.Pipe` handshake the `connect` helper makes; it adds about 0.1 s to one tier0 run, and the new rows about 0.05 s.

**ImpactSummary:** additive protocol in `internal/farmwire`; the version bump makes a listener and gate call of different builds fall back to a local run, and no existing frame or message changes shape.
