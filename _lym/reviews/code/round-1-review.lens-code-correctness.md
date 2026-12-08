```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens, walking each function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- **`gate` closure, no records** (`farmdotnet_integration_linux_test.go:240-243`). Case: the refusal subtest, where the hub holds no record yet. `rig.records` returns nil, so the closure returns `(out, nil)`, and the refusal subtest discards it. Correct.
- **`gate` closure, grouping by call id** (`:244-245`).
  - Case: run 2 of the loop, with run 1's records already on disk. `records()` sorts by `WaitStart` (`farmrun_integration_linux_test.go:376`), so the last record belongs to run 2. Run 1's call id is different, because `callID` is `"&lt;UnixNano&gt;-&lt;pid&gt;"` (`run.go:195`), so `DeleteFunc` drops run 1's records. Correct.
  - Every record of a call carries the id, because `writeRecord` sets `CallID` (`run.go:857`), and the crashed farm attempt goes through `e.writeRecord` too (`farmroute.go:430`). `DeleteFunc` works on the fresh slice `records()` built, so no shared state changes. Correct.
- **Record order inside one call.** Case: a crash rerun. The farm attempt's `WaitStart` is `wait.start` (`farmroute.go:428`). The rerun's `WaitStart` is `rerunWait.start` (`run.go:801-802`, set at `farmroute.go:718`), which is later. After the sort, the attempt comes first and the rerun last. Correct.
- **`farmRunOf`, no farm attempt** (`:180-184`).
  - Case: `call` is nil or holds only local records. `IndexFunc` returns -1 and the test fails, printing `call` and `out`.
  - Local records carry `Host == ""`: the board entry's failure shows `went to ""`, and `run.go:836` reads `Host != ""` as "on the farm". So the local rerun can never match `r.machine`, even though the rig's farm machine has this machine's name. Correct.
- **`farmRunOf`, attempt not crashed** (`:186-188`).
  - Case: a passing farm attempt returns `(attempt, attempt)`. The verdict checks then still assert the farm's Outcome, Command, RunDir and counts. Correct.
  - Case: a no-verdict, resource-shortage or memory-pressure farm attempt, followed by a rerun. `RunnerCrash` is empty, so the verdict is the attempt itself, its `Outcome` is not `"passed"`, and the test fails. That matches the decision record, which forgives only a runner crash. Correct.
- **`farmRunOf`, crashed with no rerun** (`:189-192`).
  - Case: the crash is the last record, as when the call was cancelled (`farmroute.go:423-424` reports with no rerun). `index == len-1` holds, so the test fails naming the crash.
  - Case: the crash is followed by a non-rerun record. Only `rerunAfterFarm` follows a crash (`farmroute.go:434`), so that cannot happen.
  - Correct.
- **`farmRunOf`, crashed then rerun** (`:193-195`).
  - Case: the crash, then a rerun with `Rerun=true` (`farmroute.go:742`). The crash is logged and the rerun record returned.
  - The rerun's `RunDir` is `resolveRunDir(request.root, …)` (`tierrun.go:460`), the same prime path the farm attempt gets. Its `Command` comes from the same `finishTierRun` join (`tierrun.go:458`). So the packages test's `RunDir` and `Command` checks can pass on the rerun.
  - If the rerun crashes too, the gate exits non-zero and `rig.gate` fails first.
  - Correct.
- **Packages loop, `SentDependencies` from the attempt** (`:333`).
  - Case: run 1 crashes after the transfer. `SentDependencies` is filled from `sentMissing` when `dependenciesSent` is true (`farmattempt.go:716-719`), independent of how the command ended.
  - Run 2's lease asks the farm again. The farm kept what it was sent, so `wantSent=nil` still holds.
  - Correct.
- **Umask test** (`farmdotnetumask_integration_linux_test.go:28-33`). Case: a non-crashed farm attempt. `farmRunOf` requires the farm attempt to exist, and the verdict is that attempt's record, so `Passed==2` / `Failed==0` are asserted on the farm. Correct.

No findings.

Tool calls:
1. Grepped `farmRig.machine`, `records()` and the `callID` setup in `run.go` and `ReadRunRecords`, to check call-id uniqueness and the source of the farm machine name. The manifest did not include them.
2. Read `records()`, `ReadRunRecords` and how local records set Host. My context lacked the sort order and the local Host value.
3. Grepped `report`'s `WaitStart` stamping, to confirm the attempt is ordered before the rerun under the `WaitStart` sort. The manifest did not cover `report`.

I created no throwaway repository.
