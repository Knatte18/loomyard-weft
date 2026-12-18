```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what reads, calls or asserts it and whether the diff keeps that consistent.

**Affected set per change**

1. **New key `beam.dobby_memory_max_mib`** (`keynames.go`, `config.go` Config field, ConfigSpec, the negative check and the ConfigSpec doc, `template.yaml`):
   - `configreg_test.go`: the local-denied and machine-key lists were updated. Covered.
   - `config_test.go`: `defaultsWith` takes the 16384 default. Covered.
   - `dobbyengine/doc.go` and `beamcli/doc.go` name the key in full. Covered.
   - The `scope.go` Warn names it through `keyName(dobbyMemoryMaxKey)`, as PATTERN-config-key-names asks. Covered.
   - No other doc or stencil lists beam's machine-only keys. Searched `hub_max_runs` across `internal`, `docs` and `cmd`; the only hits are runtime docs about the run cap. Covered.

2. **`State.Cgroup` record field** (`state.go`):
   - Writers are `recordStart`, `recordCgroup` and the start-ticks branch. Covered.
   - The `tick` writer at `loop.go:854-855` re-seeds `PID`/`StartTicks` on a lost record but not `Cgroup`. That is a correctness corner, so it belongs to the correctness lens; it is not an affected-set gap.
   - Other records carrying `start_ticks` (`dobbyengine/listing.go:25`, `adoptcli/check.go:72`) are separate records and are not touched by the new field. Not affected.
   - The field is `omitempty` and written through `internal/state`, so older readers ignore it (PATTERN-tolerant-records). Covered.

3. **`Deps.Confine` / `Deps.OOMKills`** (`loop.go`):
   - The only caller of `dobbyengine.Run` is `beamcli/cli.go:690`, and it is wired there. Covered.
   - The loop harness leaves both nil by default; the new subtest sets them. Covered.
   - The `dobbyengine/doc.go` lock bullet was updated. Covered.

4. **`proc.ProcessCgroup`, with `processCgroupPlatform` split out of `processOOMKillsPlatform`**:
   - The Linux and Windows implementations are both present.
   - `proc/doc.go` was updated.
   - Its only caller is `beamcli/dobbyscope.go`.
   - Covered.

5. **`dobbyengine.ScopeUnit` / `ScopeUnitPrefix`**: used only by `beamcli/dobbyscope.go`. Covered.

6. **`orchengine.WatchDobby` / `DobbyWatch`**:
   - `orchengine/doc.go` paragraph added. Covered.
   - `orchcli/doc.go` section added. Covered.
   - `pattern/PATTERN-daemon-wakeups.md` lists the new loop. Covered.
   - The guard list `unboundedWaitFiles` in `cmd/lym/daemonwakeups_test.go` does not include the new loop. **Not covered** (finding 1).

7. **Watch verb change** (`orchcli/watch.go` now starts and stops the dobby check):
   - The `orchcli` package doc covers it.
   - The `orch watch` verb's Long help is unchanged. It describes only the lock behaviour, which is not made wrong. Covered.

8. **Dobby scope behaviour as `lym beam start` describes it**:
   - `beamcli/cli.go:380-400`, the start verb's Long text, makes no claim about where the dobby runs, so it is not stale.
   - `beamcli/doc.go` was updated. Covered.

9. **Mail to the orch signed DOBBY, sent from the watcher through `NotifyOrchAt`**, checked against PATTERN-autonomy-module (`pattern/PATTERN-autonomy-module.md`, Rule 1). That rule covers "a dobby's line". This line is the watcher's own notice that the dobby is absent, which the dead dobby cannot hand to the module. It goes by the route `beam start` already uses for a refused dobby start. I judge it no violation.

10. **Commit messages and departures**:
    - Both commits carry `Root-Cause:` trailers.
    - No `Pattern-Departure:` trailer is present, and none is needed.
    - No test check is loosened; the config tests only gain the new key.
    - Covered.

11. **Declared PATTERN changes**: this round's directive declares none, so there is nothing to check.

**Findings**

1. **LOW, consistency.** Location: `cmd/lym/daemonwakeups_test.go:26-33` (`unboundedWaitFiles`).
   - Summary: the new unbounded wait is listed in the pattern's background, but not in the guard's declared file list. So the sub-second literal scan never covers it.
   - Uncovered files: `internal/orchengine/dobbywatch.go`, and `internal/orchcli/dobbywatch.go`, which holds `dobbyCheckInterval`.
   - Evidence: the background's "The guard" section says the scan runs "Over a declared list of the unbounded-wait files". The diff adds the loop to the background's "What counts" list (`pattern/PATTERN-daemon-wakeups.md`, new lines 27-28), but `unboundedWaitFiles` names neither file.
   - Fix: add both files to `unboundedWaitFiles`.

Tool calls:
1. Grep for docs naming `hub_max_runs`, other `start_ticks` records and watcher doc claims. My context had not searched for other docs or records of these shapes.
2. Read `dobbyengine/listing.go`, `adoptcli/check.go` and the `orchengine/doc.go` headings, to check whether the other start-ticks records or the watcher doc are affected.
3. Grep stencils and `beamcli` for text about a dead dobby or the orch's pane, to find stencil or help text the change could make stale.
4. Read the `lym beam start` Long help (`beamcli/cli.go:375-400`), to check its claims about where the dobby runs.

I created no throwaway repository.
