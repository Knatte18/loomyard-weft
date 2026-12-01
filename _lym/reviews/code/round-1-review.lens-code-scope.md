```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it (lens `code-scope`).

**Changes → decision (plan card)**

| Change | Decision |
|---|---|
| `farmwire` run, lease, queue and socket messages, protocol 2, run writer, `Mux.Unregister`, `RunBufferBytes` and their tests | D3, D4, D12, D14 (1) |
| `gitrepo` tar stream, exclude patterns, empty init; the `cmd/lym` pin lists | D10 (2); pins forced |
| `buildvcs` stamp | D12 (3) |
| `gaterun.RunAttempt`, `PrebuildLym` build flags, nil at both existing callers | D12 (4); callers forced |
| RAM root, `lymdirs` constants, `serve` mount and sweep, test flags, `StartFarm` ambient capability | D10, test-mode constraint (5) |
| `lymfarm run`, runner, close-on-exec files, `TestMain` git env, test-isolation rule | D12, nested-call added entry (6) |
| Scheduler, connection, run session, spool, unpack, sampler, wakeups rule, allow-list entry | D10, D12, D14 (7) |
| One held farm, relay, queue and refused state, `run_test` rewrite (has `Loosened-Check:`) | D3, D4, D14 (8) |
| Unix socket, drain, drain causes, farm lease client | D4, D14 (9) |
| `Host` and transfer seconds, wait host, report by host | D14, D18 (10) |
| Farm attempt, `finishTierRun`, `tierEnd`, farm grace and setup fields | D12, D17 (11) |
| `tierCommandEnv` (commit 21390a402) | D12 (11): the card names `WithTestCacheOff`, but it also asks for the env a local run gets, which this gives |
| Routing, listener start lock and drain wait, fallback, local rerun, `pair.go` wakeup annotations | D4, D6, D16, D17 and the `memory_mb`/`--copies` added entry (12) |
| Status `host`, `waits`, `up`, `reason`, `holders`, `queue`, `refused`, `socket_cause`; `docs/overview.md` | D18, D4, D14 (13, 8, 9) |
| `red-first` request given `farmGrace` and `farmSetup`, so its tier runs can go to the farm | none (finding 1) |

**Decision → changes**
- **D3:** the buffer and the stalled-run cancel, in `relay.go`.
- **D4:** socket, one farm, start lock, drain, bind cause.
- **D6:** `farmRoute` and `listenerLeaser.Machine`.
- **D10:** tar stream, RAM root, run directories, free-space refusal. The code removes the run directory before it releases the slot. D10 words the order the other way; card 7 words it as the code does.
- **D12:** `RunAttempt`, runner, stamp, rewrite, result. The caller's deadline adds `farmSetup`, as card 11 asks.
- **D14:** farm lease, scheduler, wait host, cancel paths. `slots: all` decodes to 0, which the farm reads as every slot.
- **D16:** `farmRoute`. Its "nothing else goes" half is broken by finding 1.
- **D17:** fallback, no-verdict record, one local rerun.
- **D18:** records, status, report.
- **Added, Septim recordings and Ubuntu 26.04:** nothing in this part needs a change.
- **Added, nested call unslotted:** runner and `farmserve/doc.go`.
- **Added, `memory_mb` and `--copies` stay local:** `farmRoute` and `TestFarmRunStaysLocal`.

**Findings**

1. **BLOCKING, class `design`: `lym gate red-first` tier runs go to the farm, where they cannot work.**
   - **Location:** `internal/gatecli/farmroute.go:79` (`farmRoute`), reached from `internal/gatecli/redfirst.go`.
   - **Path:** `red-first` runs its tiers through `runTiers: runTest` (`redfirst.go:197,209`) with `run.args = {"-overlay=" + overlayPath, "-run=..."}` (the loop at about `redfirst.go:299-306`). `runTest` reaches `runGreenAware` and then `farmRoute`, which excludes neither `red-first` nor an overlay. This diff also gave the `red-first` request `farmGrace` and `farmSetup`.
   - **Effect:** `farmRunRequest` renders the `-overlay=<caller path>` argument into the command line unrewritten. The overlay file and the base files it maps to are on the caller and are not in the tree stream, so `go test` on the farm cannot load the overlay.
   - **Verdict:** a failing result that names no failed test or package is `redFirstUnjudged` (`judgeRedFirst`). It is an ordinary failed result, not a no-verdict or retry-worthy one, so no local rerun happens. In a hub with the farm on and up, `red-first` (and the Darn-Write gate that runs it) therefore fails. I derived this from the code; I did not run it.
   - **Answer key:** D16 lets only `lym gate test` tier runs go to the farm ("Every tier may go; nothing else does").
   - **Fix:** keep a `red-first` run, or any run whose args carry `-overlay`, local in `farmRoute`, with a stay-local test row.

No decision or added entry is left unbuilt.

**Tool calls** (4)
1. Grep of slot decoding, `Priority` constants and `redfirst.go` for its run path: none of these were in the manifest.
2. Grep for the `slots: all` form, plus the `redfirst.go` run loop: the first grep did not show the decoding or how the tiers are run.
3. `gateslot/tiers.go` slot decoding and the `runTiers` definition: needed to confirm that `all` becomes 0 and what `runTiers` is.
4. `redfirst.go` verdict, overlay writer and call sites: needed to confirm `runTiers: runTest` and how a farm failure would be judged.
