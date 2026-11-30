```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. I checked whether each planned test row can reach the branch it claims, would fail on wrong code, and is not a repeat.

1. **BLOCKING, Card 5 (RAM root in `farmserve.Run`): existing tests break, and no card lists them.**
   - `Run` now mounts and sweeps `Options.RAMRoot` before it reads the pairing. Card 5 gives a zero `RAMRoot` no meaning, and lists none of these tests:
     - In-process tier0 `farmserve` `TestRun` builds `options()` with no `RAMRoot` (`internal/farmserve/serve_test.go:144-151`). It calls `farmserve.Run` at serve_test.go:160, 198, 284, 305, 331, 363, 414 and 437, outside any namespace, where it can neither mount nor create a root.
     - Tier1 tests start `lymfarm serve` without `-test-root`, so they would mount at `/srv/lf`. A non-root process cannot create that directory even inside a user namespace:
       - `TestServerDialsTheNextCandidateAndFollowsAMovedListener` (`internal/farmlisten/server_linux_test.go:57,66,86`)
       - `TestFarmListenAuthenticatesTheFarm` (`internal/gatecli/farm_integration_linux_test.go:246`)
       - `TestStartScriptInstallsAndStartsTheServer` (`internal/gatecli/pair_integration_linux_test.go:111`), whose start script never passes the flag.
   - Fix: give an empty `RAMRoot` a stated meaning (no RAM root, no run is granted), or add these tests as `Edit` targets on card 5.

2. **BLOCKING, Card 8: the `TestRun` row contradicts an existing subtest the card keeps.**
   - The card says `TestRun` "gains rows" in which a second farm is refused.
   - Existing subtest `ASecondConnectionOfAMachineReplacesTheFirst` (`internal/farmlisten/run_test.go:196`) pins the replacement the card removes. It will fail, and the Intent neither removes nor rewrites it.

3. **BLOCKING, Card 6: `runner_integration_test.go` cannot show `TMPDIR` under the run's `tmp` when `RunRunner` runs in-process.**
   - `RunRunner` sets `HOME` and `TMPDIR` "for itself" before it opens `lymtemp`.
   - In a test binary, `lymtemp.Dir()` is a process singleton that the binary already created. Per the `lymtemp` doc, "later calls return the same path until Remove", so the run directory stays outside `tmp`.
   - Setting `HOME` and `TMPDIR` in-process also changes process-global state for a test the card does not mark non-parallel.
   - Fix: test the runner through the built `lymfarm run`, or pass the environment to the commands without touching the process.

4. **MEDIUM, Card 6: the input-close row asserts "the result never written", which no Intent states.**
   - The `sleep 600` row asserts no result.
   - Card 6's Intent says `RunRunner` writes the attempt's facts to `opts.Result` after `RunAttempt` returns, and a closed input only cancels the context, so `RunAttempt` returns and a result follows.
   - Card 7 reads "no result" as no verdict. The row checks behaviour that neither card prescribes.

5. **MEDIUM, Card 12 (`TestRunFarmFallsBackAndRerunsLocally`, tier0): the "fake `farmTree`" has no seam.**
   - `runFarm` runs `runFarmAttempt` with `worktreeTree` over the worktree, and `execution` gains only `farmLeaser` and `listUntracked`.
   - `worktreeTree` runs `git ls-files` through `r.runChecked`, a spawn that tier0 bans.
   - The row also needs `acquireFarm` to find "a farm up and the listener not draining". That takes a state record, a held lock and a live pid, and the card neither names a seam for it nor states how the row sets it up.
   - Fix: add an `execution` seam for the tree and one for the farm-up read, with stated nil meanings.

6. **MEDIUM, Card 12 (`TestFarmRunCutMidRunRerunsLocally`): the local rerun would block forever.**
   - "A test of the fixture blocks until the test kills the farm's process group", and the local rerun runs the same fixture test.
   - Unless the fixture blocks only on the farm (a marker or env only the farm run sees), the rerun hangs until the tier timeout, so "reports the local verdict" fails.
   - The card names no such condition.

7. **MEDIUM, Card 9: a socket under `NewPaths(t.TempDir())` may pass the 108-byte limit, and only `TestSocket` is kept short.**
   - `Run` now binds `Paths.Socket`, which `NewPaths` derives.
   - Existing tests build paths with `farmlisten.NewPaths(t.TempDir())` (`internal/farmlisten/run_test.go:54,70,87`), and `t.TempDir()` names carry the long subtest names, so these paths can pass the limit:
     - `listening`
     - `TestRun`'s subtests
     - card 8's new `TestRun` rows
     - the hubforge hubs of the tier1 gatecli tests
   - If a failed socket bind fails `Run`, those tests break. The card neither states that outcome nor edits the helpers.

8. **LOW, Card 9: the drain row's clock seam does not exist.**
   - `drainWhen` is read "through `Options.After`'s clock", but `farmlisten.Options` has no `After` field: its fields are Addr, Token, Candidates, Paths, Register and Timing (`internal/farmlisten/run.go:24-37`).
   - The card adds no such field, so the drain row has no stated way to avoid a real one-second wait. `Timing.After` is the likely intent and should be named.

9. **LOW, Card 11 (`TestFarmRunRequest`, tier0): the revision read over a non-repository root has no stated outcome.**
   - `farmRunRequest` reads the caller's revision and modified flag "through `gitrepo`".
   - The rows run over a root that need not be a git repository, and the Intent gives no outcome for a failed read. The rows may hit an untested error path, or spawn git if the read goes through `runChecked`.

10. **LOW, Card 1: `TestRunWriter` relies on `TestConn`'s `net.Pipe` handshake, which the card does not list under Uses.**
    - The handshake is the `connect` helper (`internal/farmwire/conn_test.go`, used at `TestMux` :411).
    - The card names it only in prose, not under `**Uses:**`.

11. **LOW, Card 13 (test economy): `TestFarmStatusShowsHostsAndDownReason` partly repeats an existing test.**
    - `TestFarmListenAuthenticatesTheFarm` already asserts the farm object in `lym gate status` and its `bind_cause` (`internal/gatecli/farm_integration_linux_test.go:189`).
    - The holder-with-host part is new, but it could be a step of card 12's `TestFarmRunCutMidRunRerunsLocally`, which already holds a run on the farm and then kills it, instead of a new top-level tier1 test.

Calls made:
- I grepped the `farmserve.Run` and `lymfarm serve` call sites, the `PrebuildLym` callers, the `TestDecodePairing` subtests and the `TestMux` body, to check which tests a card change forces.
- I read `serve_test.go`'s `options()`, `TestIdentityOf` and `farmlisten` `TestRun`'s helpers, to check zero-value seams and row shapes.
- I listed the subtest names of `run_test.go`, `farm_test.go`, `report_test.go` and `runlog_test.go`, plus the replacement row and the `t.TempDir` path builders, to find conflicting rows and socket path lengths.
