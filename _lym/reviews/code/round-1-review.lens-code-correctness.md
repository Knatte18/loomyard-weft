```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens: run each function and branch the diff adds or changes on concrete inputs.

**Per function or branch: the case run, and whether it is correct**

- `treeBound.hold`, plain path. With 6 units free, a gate test takes 1 and a farm test takes 2. A third farm test then finds 0 free, waits on the cond, and wakes at a cleanup's Broadcast. Correct.
- `treeBound.hold`, same `t` held twice. `startRunner` holds, then `startGate(t)` finds `holders["TestGateRunner/x"]` and returns without taking anything. Correct.
- `treeBound.hold`, nested `t`. `TestRunFarmAttempt/row` builds a drains rig, the walk finds `holders["TestRunFarmAttempt"]`, and it returns. Correct as written; whether that bounds memory is left to the other lenses.
- `treeBound.hold`, release. The cleanup is registered first, so it runs last, after the process kills and listener ends. It deletes the holder, adds the units back and broadcasts. Correct.
- `treeBound.hold` with units larger than the bound would wait forever. No caller passes more than 2 against 6, so this is not reachable.
- `startGate`: the unit is taken before the 2-minute context is created, so a wait for a unit spends none of it. Correct for `startGate` itself. Its callers that start a clock before their first gate call are wrong; see finding 1.
- `TestGateRunner` `startRunner`: the unit is taken before `writeLease`. Correct.
- `newFarmRig`: the unit is taken before the build, install and copy. Correct.
- `copyExecutable`:
  - `Open(src)` fails: returns the bare `*PathError`, which names the path. Correct.
  - `OpenFile(dst)` fails: returns the error, `in` is closed by its defer and the fork lock is released. Correct.
  - `io.Copy` fails: `out` is closed, the error is wrapped, and the partial `dst` is left behind. Every caller's `dst` sits under a test temp dir, so it is removed. Correct in effect.
  - `out.Close` fails: the error is returned, so it is not swallowed. Correct.
- `copyExecutable` on an existing `dst`: `O_TRUNC` keeps the old file mode. The doc says "creates or truncates with mode 0o755". Every current caller writes a fresh path, so nothing breaks today, but the doc overstates the behaviour (finding 3).
- `CopyExecutable`, `InstallFarm` and `PutFirstOnPath` call sites: each `dst` is unique per test, so parallel tests never write the same file. Correct.
- `TestFarmRunStalledClientIsCancelled` (`out`), `TestFarmRunPassIsCarried` (`first`/`second`), `TestSeesTheWorktree` (`out` defined at :769), `TestFarmRunCutMidRunRerunsLocally` (`got.out`) and the farmroute phases message (`stderr`): each prints a value that is in scope at that point. Correct.
- `TestFarmRunMatchesLocal` `outcome`, `wantHost != ""` branch: it waits for `Holders == 0 &amp;&amp; Queue == 0`, and the wait is bounded by `eventually` at 30 s. With no holder and no queue, `farmWait()` is zero. `farmRun` and `localRun` both come from `history.expected` (`internal/gateslot/chooser.go:113-119`), so a tier's first farm run ties and the farm takes it. The `""` branch does not wait. Correct, but the timeout message is weak (finding 2).

**Findings**

1. **MEDIUM | design** | `internal/gatecli/test_integration_test.go:395` (`startGate` takes the unit), hitting `internal/gatecli/detachfront_integration_test.go:561-567`.
   The subtest "a launch that fails exits 1 at once…" sets `started := time.Now()` before `rig.call`, its first gate call. The heavy-tree wait therefore falls inside the window that `elapsed &gt; time.Minute` asserts.
   While three farm tests hold all 6 units for over a minute, the call fails, claiming it "did not end at once". This is the same lease-versus-unit defect that d34a17ed0 fixed for `startRunner`, left unfixed here.
   Evidence: `detachfront_integration_test.go:561-567` and `test_integration_test.go:393-395`.

2. **LOW | consistency** | `internal/gatecli/farmrun_integration_linux_test.go:927-930` (new wait), through `waitFarmStatus` at `internal/gatecli/farm_integration_linux_test.go:86-106`.
   When the wait for an empty farm times out, `eventually` fails with only "timed out waiting for gate status shows what the test waits for". The last status, with its holders and queue, is logged only when it has no farm object. The new wait's failure therefore never shows which holder or queue entry kept the farm busy.
   Evidence: `farm_integration_linux_test.go:89-104` and `test_integration_test.go:507-515`.

3. **NIT | consistency** | `internal/testkit/lymbin/lymbin.go:44` (doc of `CopyExecutable`).
   The doc says `dst` is created "or truncates with mode 0o755". With `O_TRUNC` on an existing file the mode is left unchanged, and on creation the mode is 0o755 less the umask.
   Evidence: `lymbin.go:69`, `os.OpenFile(dst, O_WRONLY|O_CREATE|O_TRUNC, 0o755)`.

**Tool calls**

1. Grep of `internal/gateslot` for `ChooseMachine`/`FarmRunTime`, plus `time.Now`/`time.Since` in the detachfront and scopes tests: needed to check the tie in the machine choice and any clock started before a first gate call. Neither was in my context.
2. Read of `detachfront_integration_test.go:556-570,764-773` and `gateslot/chooser.go:105-125`: needed to confirm the order of the timed window against the call, and how the chooser computes the run times.
