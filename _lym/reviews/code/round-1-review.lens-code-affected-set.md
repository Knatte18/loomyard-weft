```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the affected set and whether it is covered**

1. **`runproc.InProcessRecord` and `Record.InProcess`, spared by `ender.end` and `quitRecord`.**
   - Readers checked: `End`, `EndSparing`, `EndRole`, `SuspendRole` (the dobby stop in `orchcli/cli.go:398`), `EndRecord` (`hubview/runaction.go:333`, `driftengine/spawn.go:323`, `runpusher/holder.go:177`) and `QuitRecord` (`runpusher/holder.go:160`, HubOwner only).
   - Batten-role readers checked: `fabriccli/anchordeps.go` BattenLive and HubBattenLive, `pairteardown/skip.go:141`, `teardown.go:764` `registeredBattenAlive`, and `tenderengine/processes.go:123` `orphanOwner`. All read only role and liveness, so an in-process record reads the same as before.
   - Argv readers: `anchordeps.go:257` reads only RoleViewAction records, which is not affected.
   - The `runproc` doc, `pattern/PATTERN-child-processes.md` and the `end_test.go` row are updated. Covered.
2. **A pass has no process of its own; `spawnPass` moves to `dobbypass.go`.**
   - `fabriccli/anchordeps.go:503-527` `dobbyPassInFlight` still finds an in-flight pass by a live child process of the dobby. **Not covered**: finding 1.
   - `docs/overview.md:2284` is updated.
   - The "detached first pass" sites stay correct because `StartFirstPass` still spawns a process: `battencli/cli.go:636` and `:866`, `beamcli/create.go:26`, `beamcli/doc.go:64`.
   - `dobbyengine/doc.go:97` is updated.
   - `pattern/PATTERN-daemon-wakeups.md:25` still says the loop wakes on "the exit of a pass it spawned". Minor: finding 2.
3. **`passesHeld`, `BinaryReplaced` and the re-exec waiting on `len(d.flights) == 0`.** Readers are the dobbyengine doc, `spawn`, `startReady`, `resumeParkedRuns` and the `loop.go` Deps comment, all updated. The dobbyengine test Deps leave `BinaryReplaced` nil, which holds nothing, so existing tests are unaffected. Covered.
4. **`sheddriver`: the panic release in `DriveVerb`, the driver returning `ctx.Err()` when its context ends mid-step, and the move into `drivewait.go`.** The sheddriver doc is updated. `ReadDriveWait` keeps its signature, so its callers are unaffected. Covered.
5. **`shedverbs.LoopSpec.Dir`.** The only setter is `battencli/looparm.go`; when empty, `cmd.Dir` stays `""`, which is the old behaviour. Covered.
6. **`fileLengthRatchet`.** The new entries match `wc -l` exactly: arm.go 1107, dobbydeps.go 1137, drive.go 1035. The new files are 115, 123 and 130 lines, under the cap. Covered.
7. **PATTERN rules.** No declared PATTERN changes are rendered into the directive, so there is nothing to land. The background edits to `PATTERN-child-processes`, `PATTERN-dobby-runs` and `PATTERN-daemon-wakeups` match the code. No `Pattern-Departure:` trailers are in the range, and no stencil is changed. Covered.

**Findings**

1. **MEDIUM — design — `internal/fabriccli/anchordeps.go:503-527`.** `dobbyPassInFlight` still finds a pass that has started but does not yet hold its driver lock by a live child process of the dobby (the `liveUnsparedChild` loop at `anchordeps.go:478-501`). Its doc comment says the same: "A pass that is spawned but does not yet hold its lock is such a process." A pass now runs in the dobby's own process, so during its pre-lock arm and seed phase it has no child process, and the anchor-move refusal (`anchor.go:534`) can no longer see it. The diff leaves this reader and its comment wrong. Evidence: `anchordeps.go:504-506` and `:522-527`, and `dobbypass.go:526-532` (no process is started).
2. **NIT — consistency — `pattern/PATTERN-daemon-wakeups.md:25`.** The dobby loop's bullet still says it wakes on "the exit of a pass it spawned". The dobby no longer spawns a pass, and the same file's new bullet at `:87` says the pass runs in process. Evidence: `PATTERN-daemon-wakeups.md:25` and the diff of `dobbyengine/doc.go:97`.

**Tool calls**

1. `wc -l` of the ratchet files and new files, plus a grep of `QuitRecord`, `EndRecord` and `EndRole` callers and of Argv readers: the manifest held no callers of the end functions outside `runproc`, and no file lengths.
2. `hubview/runaction.go` serveEnd, the `anchordeps.go` ViewActions block, and a grep for stale one-process-per-pass claims: needed for the EndRecord caller and the Argv reader that call 1 turned up, and for the stale-claim sweep.
3. The `dobbyPassInFlight` head and a grep of process claims in `dobbyengine/doc.go` and `pattern/`: `dobbyPassInFlight` was one hop beyond the manifest.
4. The rest of `dobbyPassInFlight`, `liveUnsparedChild`, `PassInFlight` callers and `overview.md:2396-2408`: needed to settle finding 1 and the overview's per-process claims.
5. A grep of `os.Getpid()` in the batten and shed packages: to check for state keyed by pid that now equals the dobby's. Hits in `battenshed` (spawn confirmation), `battencli/wire.go:847-871` and `shedverbs/steprecord.go:74` are left unjudged within my tool budget. Whether any of them runs in the pass's own process rather than in a step child is a lead for the correctness lens.

No throwaway repositories were created.
