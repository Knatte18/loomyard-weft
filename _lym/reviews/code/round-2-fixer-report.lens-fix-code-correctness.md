```yaml
lens: fix-code-correctness
outcome: reported
```

Task: lens fix-code-correctness, checking the F1 and F5 changes by walking concrete inputs through them.

**Findings**

1. **LOW** — `internal/areacli/beamstart.go` (`relayEnvelope(out, hubPath, filepath.Join(hubPath, answer.Output))`) and the `Output` field added to `Answer`.
   - An already-running supervisor from an older binary answers a beam start with `OK: true` and no `output` key. The supervisor survives a binary replace, as the `APaneRunsAReplacedBinary` subtest shows.
   - Then `answer.Output` is `""`, and the relay opens the hub root itself (`Rel` gives `"."`). It fails with "is no regular file; way forward: remove it", which names the hub root and gives no restart advice.
   - Evidence: the code reads `answer.Output` with no empty check, and `OpenRegularBeneath` rejects non-regular files.
   - This is a narrow mixed-version case. I'm not asking for a compatibility shim, only noting the misleading error.

2. **LOW** — `internal/areaengine/supervisor.go` (`beamStart`, `s.beamStartRuns++`) and `internal/areaengine/file.go` (`BeamStartOutput`).
   - Each start now leaves a `beam-start-<worktree>-<run>.json` under the hub's area scratch directory, and nothing removes it. Before the fix there was one file per worktree.
   - The counter also restarts at 1 with each supervisor, so a restarted supervisor truncates and reuses an old `-1` file. That is harmless unless an old host is still reading it.
   - Evidence: no unlink appears anywhere in the fix, and the review's own "unverified: removal" note covers this.
   - Accumulation is the only effect.

3. **LOW** — `internal/areacli/configarea.go` (`ConfigAreaFromHost`, the `case err != nil` branch after `findAreaHub`).
   - `findAreaHub` calls `lymConfigDir` and `IsAreaHub`, and any error from either now makes `lym config area` exit 1 with `ran=true`.
   - Before the fix, `config area` was exempt and never ran `findAreaHub` in `RootCheck`, so a machine with no resolvable config directory could still run it. Now it fails.
   - `BeamStartFromHost` behaves the same way, so this is consistent with it. It is a behaviour change only on a broken environment.

**Traced, no defect**

- `ConfigAreaFromHost` with `--set enabled=false` over an area hub with an existing file:
  - `switchValue` returns "false".
  - `readSwitchFile` returns the bytes.
  - `SetValues` keeps the template's comment and sets the leaf.
  - `OpenBeneath` opens with `O_TRUNC` and the write succeeds.
  - No git runs.
- Absent file:
  - `OpenRegularBeneath` returns an error matching `fs.ErrNotExist`, and the template is used.
  - A missing `_lym/config` directory makes `OpenBeneath` fail with ENOENT, and the refusal says to use a pane.
  - That wording is slightly off, but the case is unreachable for a hub whose switch reads as on.
- `--layer local`, `--unset`, `--print`, `--resolved`, `--why`, a bare `config area` and two `--set` flags all reach the single refusal in `switchValue`.
- Inside another area, `HubRefusal` is returned. Inside this hub's own area, `findAreaHub` skips the hub and `ran` is false, so the full verb runs.
- `BeamStartOutput` has no caller left on the old signature, and the build passes.
- `beamStart` takes the counter and builds the path under `beamStartsMu`. The refusal for a start already running stays in place, so two runs never write one file at the same time.
- Both tests fail with their fix broken, per the fixer's red-check:
  - The `--layer local` refusal row, the HEAD-unmoved assertion and the `enabled: false` file assertion cover F1.
  - The glob requiring exactly one `beam-start-<name>-*.json` covers F5.

**Tool calls:** none. My context already held every changed file and the test output.

Throwaway repositories created: none.
