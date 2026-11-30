# Card 12 — gatecli-farm-routing

**Create:**
- `plan:internal/lymdirs#FarmListenerStartLockName` -> `const FarmListenerStartLockName = "listener-start.lock"`
- `plan:internal/gatecli#farmRoute` -> `func farmRoute(cfg gateslot.Config, run tierRun, e *execution) bool`
- `plan:internal/gatecli#ensureFarmListener` -> `func ensureFarmListener(location *lymcwd.Location) error`
- `plan:internal/gatecli#execution.acquireFarm` -> `func (e *execution) acquireFarm(run tierRun) (farmLease, string)`
- `plan:internal/gatecli#execution.runFarm` -> `func (e *execution) runFarm(run tierRun, lease farmLease, wait slotWait) runEnd`
- `plan:internal/gatecli#TestRunFarmFallsBackAndRerunsLocally` -> `func TestRunFarmFallsBackAndRerunsLocally(t *testing.T)`
- `internal/gatecli/farmrun_integration_linux_test.go`

**Edit:**
- `internal/gatecli#execution`
- `internal/gatecli#execution.runGreenAware`
- `internal/gatecli#runTest`
- `internal/gatecli#startFarmListener`
- `internal/gatecli/doc.go`
- `cmd/lym#unboundedWaitFiles`
- `pattern/PATTERN-daemon-wakeups.md`

**Uses:**
- `internal/lymdirs/doc.go`
- `internal/gatecli#recordingExecutor`
- `internal/gatecli#setGateKey`
- `internal/gatecli#eventually`
- `internal/testkit/lymbin#Build`
- `internal/testkit/lymbin#BuildFarm`
- `internal/testkit/lymbin#InstallFarm`
- `internal/testkit/lymbin#StartFarm`
- `internal/buildvcs#Running`

**Intent:**
A `lym gate test` tier goes to the farm when it may (D6, D16), falls back on any pre-run failure, and reruns once locally after a no-verdict or rerun-worthy farm attempt (D17).

`farmRoute` reports whether a tier run may go: the hub's `gate.farm.enabled` and the machine's `gate.farm.listen` both set, the call slotted in a hub and not inheriting its parent's slot, no `--copies`, a `go-json` counter, no `shared_build`, and no `memory_mb` cap.
A `memory_mb` tier and a `--copies` call stay local until D11 (the added entry on them): the farm cannot set a memory cap before it, since a capped scope needs the user bus the farm's env does not carry, and `--copies` runs are rare; a guard or vet step follows its tier's own counter and may go.

When the keys are set, `runTest` calls `ensureFarmListener`, which reads whether a listener is live and returns at once when one is, draining or not, so a gate call never ends a listener mid-drain; a draining listener's calls run locally until it exits and a later call starts the next.
With none live it calls `startFarmListener`, which takes `lymdirs.FarmListenerStartLockName`'s lock in the farm directory around its own live check and start, so concurrent calls start one listener (D4); `lym gate farm pair` reaches the lock through the same function, and no caller holds it around the call.
`startFarmListener` ends a live listener whose address or token differs at once only when its state records no active farm run.
Otherwise it waits for that listener's drain, which card 9 starts on the changed address or token and bounds as its drain bound states, reading the listener's lock from one second, doubling to a named ceiling of eight seconds while the lock stays held, prints that wait, and then starts the new listener; so `lym gate farm pair` never cuts a run in flight (D4).
That wait's file joins `unboundedWaitFiles` if it is not listed, and `PATTERN-daemon-wakeups.md` gains a bullet for it: it wakes only while a replaced listener drains, from one second doubling to eight seconds while the lock stays held, and spawns nothing.
A start that fails prints one line naming the cause and the call goes on, its tiers running locally.

`runGreenAware` tries the farm before `runWithSlots` when `farmRoute` holds.
`acquireFarm` writes a wait record whose `Host` is the farm's machine while it waits, then requests the lease through the seam `execution.farmLeaser`, with the tier's slot count, the call's priority and an expected run time of 0, D15's to fill (overview).
A nil `farmLeaser` means production's: read the listener state, go on only when a farm is up and the listener does not drain, and call `gateslot.RequestFarmLease` on the hub's listener socket.
Any pre-run failure (no farm, a refused or busy grant, a version mismatch, a module `farmRunRequest` returns a local reason for, and a failed tree send or a drain's refusal before the run started, which `runFarmAttempt` reports as `fallback`) gives no farm run and the cause, which `runGreenAware` prints as one line naming it before it runs the tier on a local slot (D17).
`runFarm` releases the farm lease on every `fallback`, the local reason included, before that local run starts, so a failed send never holds a farm slot.
`runFarm` calls the phase and `observer.Started` hooks as `runWithSlots` does, then runs `runFarmAttempt` with the seam `execution.farmTree` (nil means `worktreeTree` over the worktree), then:
- a verdict that `retryTier` would not rerun is reported as any tier result and the lease released;
- a no-verdict attempt is written as its own record with the farm's host and outcome `no-verdict`; a runner crash, a shortage or slice pressure is written as a first-run record as `retryTier` writes one, with its `RunnerCrash` or `MemoryPressure` mark;
- after either, it releases the farm lease, acquires a local lease of the tier's slot count through `acquireSlot` with its own wait record, takes the untracked-file listing once that lease is held, prints the rerun line, and runs the tier once through the executor seam, marked `Rerun`, outside `retryTier`;
- the rerun's result carries `retryTier`'s marks: `shortage` when it fails on a shortage again, `crash` and `RunnerCrash` when it crashes after a farm crash, and `pressureStop` after a slice-pressure farm attempt, so the closing line, `failedRunLabel` and `stopsCall` read it as they read a local rerun;
- that rerun is the tier's one rerun in the call, whatever it ends in.
`execution` gains `farmLeaser`, `farmTree` and `listUntracked`, nil meaning `gaterun.UntrackedFiles`, the seam the rerun's listing goes through.
Bound: the farm path skips nothing a local attempt runs; the green record is written by the caller as for a local pass (Constraints), and one rerun per tier per call runs on the caller (D17).

The executor passage of `internal/gatecli/doc.go` is rewritten: a farm attempt takes a farm lease of its own in place of the local slots, and its one local rerun runs outside `retryTier` on a local lease of its own, while the green record and the run records stay above the seam.

`TestRunFarmFallsBackAndRerunsLocally` is tier0 over an `execution` built by hand as `TestExecutionRunsTheAttemptThroughTheExecutor` builds one, with a `gateslot.Config` holding both farm keys in memory, a pool in `t.TempDir()`, a fake leaser whose lease implements `Release`, a fake `farmTree`, `recordingExecutor` for the local attempt and a `listUntracked` fake that records when it is called.
Rows:
- a leaser answering no farm up prints that cause line and runs once locally;
- a refused lease prints the cause line and runs once locally;
- a `farmTree` whose `Write` fails prints the tree-send cause, releases the farm lease before the executor runs, and runs once locally with no no-verdict record;
- while the fake leaser waits, the worktree's wait directory holds a record whose `Host` is the farm's machine;
- a result with the low-free-space flag writes a no-verdict record with the farm's host and no failed test, releases the farm lease, then runs the executor once under a local slot whose holder record exists during the call, with the listing taken after the farm attempt;
- a runner-crash result reruns once locally, and a second crash from the local attempt does not rerun again and ends with the runner-crash mark;
- a shortage result and a slice-pressure result each rerun once locally;
- a passing farm result never calls the executor and releases the farm lease.
It adds about 0.5 s to one tier0 run.

`farmrun_integration_linux_test.go` is tier1: each test builds `lym` and `lymfarm` through `lymbin`, makes a hub with `hubforge.CopyHub` holding a fixture Go module, sets `gate.farm.enabled` and `gate.farm.listen` with `setGateKey`, pairs, and starts the installed farm through `lymbin.StartFarm` with `-test-root`, its pairing's candidate the listener's loopback address.
Each test fails at once naming the limit when the hub's listener socket path passes 108 bytes, and the test names stay short to keep under it.
- `TestFarmRunCutMidRunRerunsLocally` (D3, D17): a test of the fixture blocks only while its working directory lies under the farm's `-test-root`, until the test kills the farm's process group; the call records a no-verdict attempt with the farm's host, reruns the tier once locally, where the fixture test passes, and reports the local verdict, and no failed test is recorded for the cut attempt.
- `TestFarmRunStalledClientIsCancelled` (D3, D14): a client the test holds through `gateslot.RequestFarmLease` runs a command printing 16 MiB and never reads; its run is cancelled once its buffer fills and its runner ends, and a `lym gate test` call on the same connection reaches its verdict.
- `TestFarmListenerStartsOnceAndDrains` (D4): four concurrent calls start one listener; a second farm is refused while one is connected; once `gate.farm.enabled` turns off with a run active, a lease the test requests through `gateslot.RequestFarmLease` on the listener socket is refused naming the drain, a gate call in the same state runs locally without contacting the listener, the active run reaches its verdict, and then the listener exits; a `gate.farm.listen` port another process holds makes the next call print the start's cause and run locally.
- `TestFarmRunStaysLocal` (D6, D16): a hub without `gate.farm.enabled`, or a machine with an empty `gate.farm.listen`, never starts or contacts the listener, and a nested call inheriting its parent's slot, a `shared_build` tier, a tier with `memory_mb` and a call with `--copies` run locally.
- `TestFarmRunSeesTheWorktree` (D10, D12): a fixture with an uncommitted edit and an untracked file; the tests see both, a file a test writes into the tree is reported as a stray file by the farm and not by a local check, the runner's own files are not, and the run directory is gone after the result.
- `TestFarmRunMatchesLocal` (D12): the same tier run locally and on the farm gives the same test output lines and the same failure report; a tier `dir` inside the worktree runs under the run's tree; and a package whose command lacks its tier tag fails as it does locally.
  Its fixture module declares the module path `github.com/Knatte18/loomyard`, and the test copies the real non-test sources of `internal/buildvcs` into it, with a `cmd/lym` that prints `buildvcs.Running()`'s revision and modified flag.
  A fixture tier with `prebuilt_lym` and no `{test_targets}` runs `"$LYM_PREBUILT_LYM"` on the farm, and the test checks the printed identity against the caller's HEAD and whether its worktree is dirty (D12).

**ImpactSummary:** `runGreenAware` gains the farm branch, taken only when both keys are set and a farm is up, so every other call runs exactly as before; `startFarmListener` takes the start lock and waits out a drain before replacing a listener with active runs, and `runTest` starts a listener when none is live.
