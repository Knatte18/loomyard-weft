```yaml
lens: bound-breaker
outcome: reported
```

Lens: bound-breaker. I attacked the record's claims and bounds and broke five; the rest held.

**Findings**

1. **BLOCKING, D6 (kept refusal assertions check only Go-filled values, never the wording).** This conflicts with `PATTERN-refusal-way-forward`, and the record does not say so.
   - Evidence: `pattern/PATTERN-refusal-way-forward.md` says "A test that reaches a refusal asserts its message, way forward included."
   - Counterexample: a kept battencli flow step that reaches the non-prime refusal. Under D6 it may assert only the slug, so the refusal can lose its way-forward command and still pass.
   - Fix: keep the message and way-forward assertion on every refusal a kept test reaches, or name the entry as changed and say why. The prompt says an entry cannot be waived silently.

2. **MEDIUM, D9 and D3 (loop flow promises "lock and wakeups"; D9 promises no real wait and 0 sleep seconds).** The lock wait cannot be injected on every path.
   - Evidence: `loop.go` sets `wait := lock.ProbeGrace` for any start that is not a re-exec. `ProbeGrace` is a package const of 250ms in `internal/lock/lock.go`. Only `Deps.ReexecLockWait` is a field, and the wait itself runs in `lock.AcquireWriteLockWithin` in real time.
   - Counterexample: a loop-flow step for "a second fresh dobby is refused because another dobby holds the lock" waits a real 250ms. The sampled sleep can then stay above 0, which breaks the D9 criterion.
   - The other way round, dropping that step leaves the refused-start effect untested, which breaks "no rule left untested".
   - The record needs to say which happens: the refused fresh start stays as one step that accepts the 250ms, or the probe wait becomes a `Deps` field. The second is a production change in `internal/dobbyengine` only; `internal/lock` is out of scope.

3. **MEDIUM, D8 (a kept flow may use only fakes the inventory already lists).** The kept operator-step halt flow breaks this.
   - Evidence: `knockoff_relay_test.go` declares `quietCreel`, a hand-written `relayengine.Creel` that stands in for creel's store. No file under `docs/research/no-fake-other-modules/` names it. The dobbyengine rows there list `noticeFake`, `passFake` and others, but not this one, nor `piecerShuttleFake` or `triageAgentShuttleFake`.
   - The flow D3 keeps ("operator-step halt through the real run relay") therefore uses an unlisted stand-in.
   - Fix: reword the bound (for example, "fakes the kept tests already use; no new kind"), or say what replaces `quietCreel`.

4. **MEDIUM, D10 and the D5 criterion (before figures "of the merge base"; after must be "below 5462").**
   - No lym verb reports a merge-base figure. `package_costs` holds only a `latest` row for battencli `tier1`, with no baseline (only `tier2` has one). That latest row is whatever run last measured the package, here neve at 14:49 on 2026-12-19, not the merge base.
   - The two peers in Code-Burler-Fix (`git-reads-in-process`) and Describe (`loomcli-pair-beam-git-cut`) move fabric and loomcli git reads in process. If either lands, battencli's `tier1` git calls fall no matter what this task does. "Below 5462" then proves nothing about D5.
   - Separately, the claim that only a whole-package run prints a cost line is wrong. Per `PATTERN-test-speed`, every binary through `testmain.Main` prints one; only whole-package runs count toward a baseline.
   - Fix: name 5462 as the before figure and its source plainly, and say how the after figure is compared once the parent has moved, for example a whole-package gate run of the change set beside the same run on its merge base after merging the parent.

5. **LOW, D2 criterion ("no other `_test.go` file of the package declares a harness or fake type") against D7 ("the guards stay as they are").**
   - `TestBattenDriverDeps` (kept by D7) calls `newFakeReceiver`, which `run_test.go` declares. The criterion forces that type into `flowrig_integration_test.go`, a `tier1` rig full of `hubforge` copies, so `tier0` guards would depend on a support file with spawning helpers.
   - dobbyengine's `knockoff_relay_test.go` is in the external package `dobbyengine_test`. It cannot see an internal `rig_test.go` except through `export_test.go`, which itself declares the `OperatorHalt` wrapper types.
   - Fix: allow `export_test.go`, and let battencli keep a `tier0` rig file apart from its flow rig.

**Claims attacked**

| Claim | Result |
|---|---|
| D4: the two dobbyengine `tier1` tests start nothing (package `tier1` cost line shows 0 processes; `stencilkit` cannot import `os/exec`) | held |
| D4: battenshed's child-process test stays `tier1` | held |
| D6: kept refusal assertions check only Go-filled values | broken (1) |
| D7: guard names exist (`TestToldGeometryInvariant_AllowlistOnly` in dobbyengine, `TestBattenDriverDeps`, `TestWire_EverySeamFilled`) | held |
| D7 "unchanged" alongside the D2 criterion | broken (5) |
| D8: kept flows use only listed fakes | broken (3) |
| D9: no real wait and 0 sleep seconds | broken (2) |
| D10 and D5: merge-base before figure, "below 5462" | broken (4) |
| Constraint: ratchet entries for `innerrun.go`, `wire.go`, `arm.go` | held |
| Constraint: dobbyengine and battenshed make 0 `tier1` git calls | held |
| Constraint: `dobby-pass-pause-followup-ed4690` has not started | held (board shows layer C, pending) |
| D1: the lock re-exec wait choice can be a pure rule | held for choosing the duration; the wait itself cannot (see 2) |

**Tool calls**
1. Read the dobbyengine guard and tier1 test headers, `quietCreel`, the `stencilkit` body and an inventory grep: my context lacked the test names, the external package and which fakes the inventory names.
2. Read battencli guard helper use and dobbyengine `loop.go`'s lock wait, plus `lock.ProbeGrace`: my context lacked whether the wait is injectable.
3. Read `PATTERN-refusal-way-forward`'s rule lines and `lock.go`'s acquire functions: the parent never read that pattern's background.
