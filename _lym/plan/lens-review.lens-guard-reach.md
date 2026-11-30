```yaml
lens: guard-reach
outcome: reported
```

Findings, guard-reach lens:

1. MEDIUM. Card 12, D17 fallback and rerun: the rows of `TestRunFarmFallsBackAndRerunsLocally` cannot reach the fake leaser as specified.
   - `acquireFarm` first reads the listener state and goes on only when a farm is up and the listener is not draining (card 12 Intent).
   - "Up" goes through `internal/gatecli#liveListener`. That needs a state record with no `BindCause`, a running `PID` and a held lock (`internal/gatecli/farm.go:229-233`).
   - `farmRoute` also needs `gate.farm.enabled`, `gate.farm.listen`, an `execution` with a `pool` and a hub `location`.
   - The card names only a fake leaser, a fake `farmTree`, `recordingExecutor`, a pool and a `listUntracked` fake. No row sets up a live listener record and its held lock, as `TestFarmStatusReadsALiveListenerByItsLock` does (`internal/gatecli/farm_test.go:65`), and no config with both keys.
   - As written, every row stops at "no farm" and runs locally. The low-free-space, runner-crash and passing-result branches go unreached.
   - Fix: name the live-listener and config setup, or put the leaser seam ahead of the state check.

2. MEDIUM. Card 7 against D17, a farm-side pre-run failure: the plan does not say where such a failure goes.
   - `runSession.run` refuses a tar entry that leaves `tree`, and runs `gitrepo.InitEmpty`. Starting `RunnerBinary` can fail too. In card 6, the prebuild uses `go` from PATH, ignoring `lymdirs.FarmGoDirName`.
   - Card 7 says nothing of what result each of these produces.
   - Card 11 says "A result's refusal is the tier's refusal", and a refusal halts the call (`internal/gatecli#execution.report`, run.go:778).
   - So an unpack, init or runner-start failure, or a farm with no `go` on PATH, either halts the call with a refusal or goes unspecified. D17 wants a pre-run failure to run locally, or to count as no verdict.
   - A tier command failing with exit 127 because `go` is missing would read as a false red.
   - Fix: card 7 should say these end as an empty `FrameRunEnd` (no verdict), or as a distinct fallback flag the caller turns into a local run.

3. MEDIUM. Card 11, `farmRunRequest`: its local-reason branches for a `vstest` counter and for a tier with `results` set cannot be reached.
   - Card 12's `farmRoute` already admits only a `go-json` counter.
   - `results: trx` fits only a `vstest` tier (`internal/gateslot#Tier` doc, tiers.go:42-44; checked at tiers.go:286).
   - So `TestFarmRunRequest`'s `vstest` and `results` rows test branches that upstream validation rules out. Drop them, or make them fail-loud wiring guards.
   - The outside-worktree `dir` branch is reachable.

4. MEDIUM. Card 5, D10's remount refusal: the branch where the kernel refuses a remount ("logged at Warn and the start goes on with the old size") is unreachable in any test.
   - The size is the constant `FarmRAMRootSize` = `16g`, passed from `cmd/lymfarm#serve` with no override. A test's root never holds more than 16g.
   - `ramroot_integration_linux_test.go` has only the remount-over-tmpfs and sweep rows.
   - The Constraints record that a remount below use is refused inside `unshare -Urm`, which makes a row possible if the size can be set in test mode, for example through a size alongside `-test-root`.

5. LOW. Card 9, D4's bind failure on the socket: the card says `Run` serves the unix socket "once bound", but not what happens when the socket listen fails.
   - D4 requires a listener that cannot bind to exit with the cause shown in `lym gate status`. Only the TCP failure writes `BindCause` today (`internal/farmlisten#Run`, run.go:60-66).
   - A socket path past the 108-byte `sun_path` limit is plausible in card 12's tier1 hubs. The hub root is `t.TempDir()` (`internal/hubforge/template.go` CopyHub line 36), and the socket sits at `<root>/_bolt/.lym/farm/listener.sock` (`internal/fabriclayout#HubScratchDir`), under long test names.
   - When it fails, every gate call falls back with no reason recorded.
   - Fix: record a socket bind failure in `BindCause` too.

6. LOW. Card 12, how the farm branch reaches `runWithSlots`: `runFarm` runs outside `internal/gatecli#execution.runWithSlots`, which alone calls `request.phase(runPhase{State: phaseRunning})` and `observer.Started` (run.go:762-767).
   - A farm-run tier never fires `TierObserver.Started` (`RunGate`'s callers) or the detached runner's phase. A local or rerun tier does.
   - The card names neither call, so both are skipped on the farm path.

Tool calls:
- `grep checkoutRoot` in `internal/gatecli`, plus `hubforge`/`fabriclayout` path functions: my context lacked whether red-first's checkout root can reach a `go-json` farm route. It is set only in `redfirstdotnet.go`, so it cannot, and no finding results.
- `sed` of `internal/hubforge/template.go` CopyHub and `grep BoltDir`: my context lacked where a fixture hub's farm directory sits, which I needed for the socket path length in finding 5.
