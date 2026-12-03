```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I traced each function and branch the diff adds or changes against concrete inputs.

**Function/branch list**

1. **`childSpawnError`, `case shedrun.StartDriverStartingKind`** (`internal/battencli/wire.go:555`) — correct.
   - A non-nil `runErr` with `{"kind":"driver_starting","ok":false}` wraps `ErrChildDriverStarting` and the run error.
   - An output with no kind, or another kind, does not wrap it.
   - A nil `runErr` returns nil before the switch, as before.

2. **`runDriverSpawnAndWait`, the deadline refusal** (`internal/loomcli/start.go:509-515`) — correct.
   - With result `awaitRunLockDeadline` and a nil error, it releases the bootstrap lock and writes an `ErrFields` envelope with kind `driver_starting`. The start returns without proceeding (`start.go:722-724`) and tears nothing down, so the detached driver keeps running.
   - When `lockHeld` itself fails, `awaitRunLock` returns its error, which `start.go:503-507` reports as a plain error with no kind. Batten then still fails hard on a genuine lock-read failure, which is correct.

3. **`dispositionForHandshake`** (`internal/loomcli/bootstrap.go:168`) — correct. Only its doc comment changed; the deadline still maps to refuse.

4. **`Call`, first spawn with no status, Spawn returns `ErrChildDriverStarting`** (`innerrun.go:519-547`) — correct.
   - It skips the hard-error branch, writes no marker, sets `baseline`, and leaves `respawns` alone because this is not a respawn. It returns `Yield` and the deferred `saveMemory` runs.
   - The next pass finds the bootstrap-seeded running status unconfirmed. If the driver lock is held it adopts; otherwise it respawns. Nothing is left inconsistent.

5. **`Call`, respawn with Spawn returning `ErrChildDriverStarting`** (`innerrun.go:539-547`) — correct.
   - `respawns` goes up by one and `respawnStatusTime` is set to the later of the post-spawn status mtime and the progress time taken before the spawn, then the pass yields.
   - On the next pass, progress is not after `respawnStatusTime` unless the child wrote, so the count holds.
   - After `respawnCap` it stops spawning. At most `1 + respawnCap` drivers can be started, because the first spawn is not counted.

6. **`Call`, a respawn while an earlier lockless driver A is alive** — correct.
   - B's bootstrap spawns B. Whichever process first reaches `DriveVerb` takes the lock (`internal/sheddriver/drive.go:657`). The loser refuses after `ProbeGrace` with no side effects: stale files are removed only after the lock is held (`drive.go:672`), and its refusal goes to the driver log, which is opened in append mode (`drivewiring.go:477`).
   - B's handshake checks `lockHeld` first, so it reports ready whichever driver holds the lock. B's start then succeeds and batten records the confirmation. That is correct, because a driver is at work.

7. **`Call`, context cancelled during a Spawn that returns `ErrChildDriverStarting`** (`innerrun.go:519-547`) — inconsistent, NIT.
   - Every other post-spawn path calls `cancelErr` first. This branch returns `Yield` with a nil error.
   - It is unreachable in production: the lym CLI never cancels its context (`innerrun.go:31`), and the spawn's `exec.Command` is not tied to ctx.

8. **`resumeAwaitingChild` receiving `ErrChildDriverStarting`** (`innerrun.go:1095-1129`) — falls through to `hardEnd`, but is not reachable in practice.
   - `start`'s `halted()` reads awaiting as not running on the first poll (`start.go:493-499`), so the deadline is not reached. The one exception is a status read that fails on every poll for the whole 30 s budget.
   - No finding.

9. **`binaryRestep` receiving `ErrChildDriverStarting`** (`innerrun_binaryrestep.go:139-149`) — not reachable in practice, for the same `halted()` reason (blocked or failed status). Even if reached, it is counted as an attempt and retried without failing the row, which is acceptable.

10. **`TestInnerRun_LateDriverIsAdoptedOnALaterCall`** — correct.
    - The first Call reads `found:false`, the spawn is refused as starting, the Call yields, and no marker is written.
    - The second Call reads running and unconfirmed; with `ChildDriverLockHeld` true it adopts and writes the marker. The spawn count stays at 1.

11. **`ARespawnWhoseDriverIsStillStartingCountsTowardTheCap`** — correct.
    - Each refused respawn bumps status inside Spawn. The post-spawn `baseline` absorbs the bump, so it does not count as progress.
    - Four passes produce three spawns. The old code fails this test, because there the refusal is a hard error and the count is never incremented.

**Findings**

- **NIT · design** · `internal/battenshed/innerrun.go:519-547`. A cancelled context during a spawn refused as `ErrChildDriverStarting` returns `Yield` with a nil error instead of the cancel error that every other post-spawn path returns via `cancelErr`. Evidence: `innerrun.go:520-523` (the cancel check sits only in the non-starting branch) against `innerrun.go:546-547`. Not reachable in production (`innerrun.go:31`).

No other correctness finding: every other branch I ran produced the right result and left state consistent.

**Tool calls**

- `internal/loomcli/start.go` 690–741: the caller of `spawnOrAwaitPark`, to check whether a refused start tears down the spawned driver. The manifest stopped at line 580.
- `internal/sheddriver/drive.go` 630–680: `DriveVerb`'s lock acquisition and refusal order, to check that the losing driver of the race has no side effects. Not in the manifest.

No throwaway repositories created.
