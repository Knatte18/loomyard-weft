```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness, over the F2–F9 change set.

**Findings**

1. **LOW**: `internal/areaengine/supervisor.go`, the `s.beamStarts[name]` / `proc.IsRunning(running)` check in `beamStart`.
   - A pid from a start that has ended can later belong to an unrelated live process. The guard then refuses a new start in that worktree until that process exits.
   - The stored value is a bare pid. A `StartTime` comparison, as `awaitProcessEnd` does, would close this.
   - Evidence: `proc.IsRunning` (`internal/proc/proc_linux.go:31`) only checks that the pid is alive and not a zombie. The map entry is never cleared.
   - The case is rare, and the refusal's way forward (wait, then run again) does not clear it.

2. **LOW**: `internal/areacli/area_test.go:1420` (F2 subtest).
   - I could not confirm that it fails once `BeamStartFromHost` answers ran=false over an area hub.
   - The gate reported `TestArea` as skipped on this kernel (`--- SKIP: TestArea`). The fixer's red-check therefore never ran, and the report must list it as not red-checked.
   - By reading, the subtest should fail in that case: the output file `BeamStartOutput(hub, base(prime))` is written only by the inside run. Nothing earlier in the file runs `beam start`, since line 1422 is the only call.
   - A stale file from another subtest is ruled out for the same reason.

**Checked and correct**
- **F3:** `Timeout: bootAnswerTimeout` is a field of `Request` (`protocol.go:89`), and `Call` honours it (`client.go:75`).
- **F9:** `readEnd` stats, seeks to `max(0, size-limit)` and reads at most `limit` bytes, so the file's end is kept. A file under the cap is read whole. `OpenRegularBeneath` returns `*os.File`, so the signature fits.
- **F4:** `finishVerb[startResult](cmd, nil, err)` mirrors the `finishVerb[detachedStop]` call in `hubstop.go:78`, and the build and vet passed. The refusal text is unchanged and now comes before `BeamStartFromHost`. `start` has no other caller, so removing its check breaks no one.
- **F5, zombies:** `IsRunning` treats a zombie as not running, so a finished start never blocks a rerun. The lazy map init happens under `beamStartsMu`, so there is no nil-map write. Holding the mutex across `Launcher.Start` adds no new serialisation, because `Launcher.mu` already serialises it.
- **F6:** `Load`, then `Stat`, then `LoadOrStore` leaves at most a benign duplicate-warning race. The `Stat` is repeated on each call for a hub with no area file, with no behaviour change.
- **F7, F8:** text only.

**Tool calls**
1. Read `internal/proc/proc_linux.go` (first 70 lines), to see whether `IsRunning` counts a zombie (my context lacked it).
2. Ran `grep` for `"beam", "start"` and `BeamStartOutput` in the areacli tests, to see whether an earlier subtest could leave a stale output file. The same call grepped for tests of the unused-area-file warning, and found none.

No throwaway repositories created.
