```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input.

**Functions and branches checked**

- `cmd/lym/farm.go` `farmModeArgs`:
  - `[]` → not a farm mode. Correct.
  - `["gate",…]` → not a farm mode. Correct.
  - `["farm"]` → `([], true)`, so `runFarm([])` exits 2. Correct.
  - Bare `["serve",…]` and `["--probe",…]` → passed through whole. Correct.
- `runFarm`:
  - `["run"]` (length 1) → default branch, exit 2. Correct.
  - `["commands","a"]` → exit 2. Correct.
  - `["commands",dir,tc]` → commands mode. Correct.
  - A serve that returns normally → `os.Exit(0)`. Correct.
- `farmFail` and `farmExitUnknown` → print a `lym farm:` line, then exit with the code they are given. Correct.
- `farmServeCommand`: `ErrRunning` → 3, `ErrMachineProbe` → 4, any other error → 1. Correct.
- `farmProbeCommand` with `-test-self-check-mismatch` anywhere in the args → the flag is removed before parsing. Correct.
- `farmServeOptions`: an unknown flag or a positional argument → exit 2. `-slots 0` keeps the default. Correct.
- `farmInitCommand`: a `ParseRunnerArgs` error → message, then exit 2. Correct.
- `launch.modeArgs` → `[farm run flags… runDir]`. `RunInit` execs `[farm commands runDir tc]`, which `runFarm` sees as 3 args. Correct.
- `restartAs` → `[bin farm serve args… -swapped]`. Correct when the binary is a lym. Wrong when it is the restored old `lymfarm` (finding 1).
- `runProbeUntilStarted` with an incoming old `lymfarm` from a pre-change hub → exit 2 → "its probe failed", refused for good. This is the intended one-way door. Correct.
- `swap`, first update after a migration (own is `<install>/lymfarm`, installed is `<install>/lym`) → own is renamed to `.previous`, the new build to `lym`, and the server restarts as `lym`. Correct.
- `swap`, a later update → same steps. Correct.
- `restorePrevious` when `.previous` is the old `lymfarm` → wrong (finding 1).
- Start script (`pair.go`), no server running, `<install>/lym` absent → fetches, installs and execs `lym farm serve`. Correct.
- Start script, lock held by an old `lymfarm` server → fetches, moves the build to `<install>/lym`, execs it, and hands the pairing to that server. Correct.
- Start script, a `.previous` that is an old `lymfarm` → its probe exits 2, the probe returns 1 and the script moves on. Correct.
- Start script, a migrated lym sitting at `<install>/lymfarm` and the fetch fails → no fallback to that binary (finding 2).
- `farmlisten` `update` → `LymBinary` resolves, the digest is compared, and the down text is renamed. An unresolved path gives `FarmBinary=""`, and none is sent. Correct.
- `newReleaseFetch` and `parts` → two parts are spooled, and the pending map is built from the same list. Correct.
- `lymrelease` `Holds` → missing lym: false, nil. Mismatch: false. Correct.
- `installParts` → lymfarm steps removed, lym staging unchanged. Correct.
- `Verify` given an old manifest carrying `lymfarm_sha256` → `json.Unmarshal` ignores the key. Correct.
- `gatecli` `farmReleaseMachine`, `runFarmPair` refusals and `startFarmOverSSH` → errors propagate unchanged. Correct.
- `tools/deploy` `run`: a build failure → error, nothing renamed. A stat failure → error. Correct.
- `writeRelease` → hashes lym only. Correct.
- `lymbin.InstallFarm` → copies the binary as `<dir>/lym`. Correct.
- `farmRig` and `TestFarmPair` → the hub's lym and the farm server are the same file, sharing one directory and lock path. Correct: the hub's own lock and pid files are not the farm's names.

**Findings**

1. **MEDIUM** · design · `internal/farmserve/update.go:482-495`, via `serve.go:246-250`, `serve.go:193` and `restart_linux.go:17-18`
   - **Summary:** On the first update of a farm that still runs `lymfarm`, a swapped lym start whose start probes fail does not fall back to the old server. `restorePrevious` renames `lymfarm.previous` (the old `lymfarm`) back over `<install>/lymfarm`. `Run` then calls `restartAs`, which execs it with `farm serve … -swapped`. The old `lymfarm` `main` knows no `farm` word, so it exits 2 (`cmd/lymfarm/main.go` at base, `exitUnknown`).
   - **Result:** The farm ends with no server. The lock is already released and `.previous` is consumed. The record's rollback ("puts the previous binary back and restarts as it") and its "no operator step" migration both break on this path.
   - **Fix:** Restart in the bare `serve` form, which both binaries accept. Add a test with an old-form previous binary that refuses `farm`.
2. **LOW** · design · `internal/gatecli/pair.go:746-784`, with `update.go:398-410`
   - **Summary:** A server migrated by an old `lymfarm` keeps its lym at `<install>/lymfarm`. The start script looks only at `<install>/lym` and `.previous`. After a stop, such as a reboot, every start re-fetches the full build, and when the fetch fails it never falls back to that working binary.
   - **Result:** The 95 MB `<install>/lymfarm` stays on disk for good. Only an update moves it, via `swap`'s rename of own to `.previous`; a start never does.
   - **Note:** This contradicts the change description's claim that "the next update or start moves it to `<install dir>/lym`" (`_lym/landing/summary.md:36`).

No tool calls made. No throwaway repository created.
