```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff adds or changes with one concrete input.

**List: function or branch, the case run, verdict**
- `IsExemptCommand`, `lym config` with args `["area"]`: exempt. With `["gate"]`: not exempt. `lym config reconcile` with nil args: not exempt. `lym beam start` and `lym beam start x`: exempt. `lym beam stop`: not exempt. Correct.
- `RootCheck` and `checkAreaHub` with args passed through: both `main.go` call sites pass `args`. Correct.
- `BeamStartFromHost`:
  - Off Linux: `ran` false. Correct.
  - `canonicalCwd` fails: `ran` false, so the plain start runs. Correct.
  - No area hub found: `ran` false. Correct.
  - Found while inside another area: `HubRefusal`. Correct.
  - `AreaOn` false because only a live process keeps it an area hub: `HubRefusal` gives the gone-file way forward. Correct.
  - `AreaOn` read error: error, `ran` true. Correct.
- `BeamStartFromHost` with a slug and `--all` together: the supervisor refuses with a misleading message (finding 3).
- `BeamStartFromHost` from `lym machine start`'s per-beam children with `--no-prime-claim`: the flag is dropped (finding 1).
- `beamStartInArea`:
  - cwd equal to the hub root: `worktreeHolding` refuses with a way forward before `start`. Correct.
  - `start` fails, `Dial` fails, or the answer is not OK: error, exit 1. Correct.
  - `Call` times out after 30s while the launcher serves a concurrent waiting boot: misreported (finding 2).
- `awaitProcessEnd`:
  - Process already ended and reaped before the first read: returns at once. Correct.
  - Zombie: waits until the launcher's `Wait` goroutine reaps it. Correct.
  - Start time changes: counts as the end. Correct.
  - Waits at 1, 2, 4, 4… seconds, so never more than one wake a second. Correct.
- `relayEnvelope`:
  - Missing file, FIFO or directory: error with way forward. Correct.
  - Empty file: `data[0:]` is empty, unmarshal fails, error with way forward. Correct.
  - Partial JSON line: error. Correct.
  - `{"ok":false,...}`: printed, exit 1. `{"ok":true}`: exit 0. Correct.
  - Output over 1 MiB: the wrong "last line" is read (finding 5).
  - Two starts in the same worktree at once: the envelopes cross (finding 4).
- `beamcli` start `RunE`, ran with an error: `output.Err` exit 1. Ran with nil error: the relayed exit code. Not ran: the original `start`. Correct.
- `startProcess` with `Output`:
  - Open fails (FIFO with no reader gives ENXIO, or a link): refusal. Correct.
  - `cmd.Start` fails: deferred close, refusal. Correct.
  - Success: the parent copy is closed after `Start` and the child is reaped by its goroutine. Correct.
- `supervisor.beamStart`:
  - Relative worktree, unresolvable worktree, or wrong parent: refusal. Correct.
  - Launcher error: refusal. Correct.
  - Output path: `filepath.Rel` of a path under `HubRoot`. Correct.
  - The hub area directory is created by `prepareStart`'s cache mkdir at a fresh start (`internal/areacli/geometry.go:215`, `start.go` `prepareStart`). Correct.
- `beamStartArgv`, the table rows plus `Argument "--"`: refused. Correct.
- `areaBoot` and `warnUnusedAreaFile`:
  - Switch read error: returned as before.
  - Switch on: refusal as before.
  - Switch off with no area file: stat fails, no warning. Correct.
  - Switch off with an area file: warning. Correct.
  - Config dir unresolved: no warning, silent. Acceptable.

**Findings**

1. MEDIUM, design, `internal/beamcli/cli.go:379`: the area path drops `--no-prime-claim`.
   `lym machine start` starts each owned beam with `beam start &lt;slug&gt; --no-prime-claim` because "this verb claims none" for a prime with no owner. Over an area hub that child now goes through `BeamStartFromHost`, which takes only the slug and `--all`. The run inside the area can then claim the unowned prime, against the caller's explicit request.
   Evidence: `internal/machinecli/start.go:306` and `:336`, `internal/beamcli/cli.go:379` (`BeamStartFromHost(..., slug, all)`), `beamStartArgv` in `supervisor.go` (no flag carried).

2. LOW, design, `internal/areacli/beamstart.go:133`: a 30-second call can wait behind a 2-minute launcher hold.
   `client.Call(req)` uses the default 30s `callTimeout`. The supervisor's `beamStart` waits on `Launcher.Start`'s mutex, which a concurrent `boot` holds for a waiting `boot-session` start of up to `launcherCallTimeout` (2 minutes). The host then reports "the supervisor gave no answer" with the way forward `lym area stop`, then `lym area start`, while the beam start is still launched once the mutex frees and nobody relays its envelope.
   Evidence: `internal/areaengine/client.go:17`, `supervisor.go:49`, `supervisor.go` `boot` (`Wait: true`) and `Launcher.Start` (`l.mu.Lock`).

3. LOW, design, `internal/areacli/beamstart.go:124-127`: a slug with `--all` gets a misleading refusal.
   The host sends `Argument: slug` with `Action: all`. The supervisor refuses with "a beam start takes no action but \"all\"…". Its way forward says to run `lym beam start [slug] [--all]` from a host shell, the very command just refused. Without the area, `beamcli`'s `start` gives a clear refusal: a slug and `--all` are exclusive, drop one.
   Evidence: `internal/beamcli/cli.go` `start` (exclusive refusal), `supervisor.go` `beamStartArgv` (`case req.Action != ""`).

4. LOW, design, `internal/areaengine/file.go` `BeamStartOutput`: two concurrent host `lym beam start`s in one worktree share one output file.
   Each launch truncates `beam-start-&lt;worktree&gt;.json` with `O_TRUNC`, so one host can relay the other run's envelope, or find a truncated or empty file and report "left no envelope".
   Evidence: `launcher_linux.go` `startProcess` (`O_TRUNC`), `beamstart.go:141`.

5. NIT, design, `internal/areacli/beamstart.go:166`: the size cap keeps the start of the file, not the end.
   `io.LimitReader(file, maxEnvelopeBytes)` keeps the first 1 MiB, so output past that cap loses its real last line and is reported as no envelope. Unlikely in practice: the start writes one envelope line to stdout.

No throwaway repositories were created.

Tool calls:
1. grep for `callTimeout`, `launcherCallTimeout`, `HubDir` and `NoPrimeClaimFlag`: the manifest lacked the timeout values and the callers of the dropped flag.
2. Read `internal/machinecli/start.go:300-370` and the `HubAreaDir` users: needed to confirm the per-beam `--no-prime-claim` caller and whether the output file's directory exists.
3. Read `internal/areacli/geometry.go:205-235`: needed to confirm the area start creates the hub area directory, through the caches under it.
