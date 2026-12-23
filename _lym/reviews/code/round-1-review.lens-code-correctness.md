```yaml
lens: code-correctness
outcome: reported
```

Task: run every function and branch the diff changes on concrete cases, and report where the result is wrong.

**Cases run**

| Function or branch | Case | Result |
|---|---|---|
| `cacheFaultWatcher.Write` / `endLine` | empty write, line split over writes, line over 64 KiB, last line with no newline | correct |
| `goEnvToolchain.cacheFaultIn` | #524's line; object `-d` path; `build-output` event; test `output` event; malformed JSON | correct |
| same | empty `$WORK/b1/x.cgo1.go` | **wrong, finding 3** |
| `dropDamaged` | named object, empty object, no object, entry under 3 fields | correct |
| `dropWrittenSince` / `dropGoCacheEntries` | no cache directory, file removed meanwhile | correct |
| same | another I/O error | the walk stops, **finding 5** |
| `mendCaches` | exit 0 with a match, low space with a fault, no result | correct |
| `run` / `runCommands` / `awaitRunner` | low space with a build key, cancel, overdue runner, unreadable result | correct |
| `floorMB` / `floorPressure` | size 0; 10000 MB with 9 active; free space equal to the floor | correct |
| `measure` / `grantHeads` / `grant` | second head after a grant, pending update, running trim, drain, holders changed between | correct, no endless `again` loop |
| `weigh` right after a trim | 4500 MB free, none active, two queued | correct, the second is held |
| `chooseTrim` / `trim` / `trimLive` | short 0, short above what is held, own-user root | correct |
| `AttemptEndOf` | cache fault with a whole JUnit file, low space with a refusal | correct |
| `faultedOnFarm` | no verdict through a missing JUnit file | **wrong, finding 1** |
| same | shortage marker beside a build failure | **wrong, finding 2** |
| same | rerun stopped by memory pressure or a crash after another first cause | **wrong, finding 4** |
| `awaitPeersAhead` / `needsPeer` | plan of 0 or 1 run, first run needs a peer, farm off, cancel, `RouteFail` | correct |
| `placeRun` / `rerunOnPeer` / `failPlacement` | fallback, no peer left, cancel | correct |
| `addRun` / `unjudgedRuns.add` / `closingLine` / `stopsCall` | fault alone, beside pressure, beside a real failure, not run | correct |
| `closeHalted` | fault, then a halt of another kind | **wrong, finding 6** |
| `endedUnjudged` / `judgeDotnetRedFirst` | log with the fault line | correct |
| `runAndRecord` / `Unjudged` / `farmFaultDetail` | timeout beside a fault, unreadable log | correct |
| `judgeBatchGate` / `failedWithNoFailingRun` / `gateStop` / `gateHaltKind` | fault, crash, budget-only, pre-verify, already landed | correct; the reorder changes the outcome of a farm fault only |

**Findings**

1. **BLOCKING, design, `internal/gatecli/farmfault.go:16`.** A tree that does not compile is reported as a farm fault in a JUnit tier pinned to the farm.
   - **Case:** a `nextest` tier's build fails with exit 101 and writes no JUnit file. The farm then sends no chunks, so `complete()` is false and the attempt ends as `EndNoResultsFile`, which sets `noVerdict`.
   - **Result:** the rerun on a peer ends the same way, and `faultedOnFarm` returns true. The call closes with the farm fault line, no fixer runs, and Finalize halts as the transient `no-failing-run`. Every resume repeats it.
   - **Before the diff:** the same end counted as a judged failure. An unpinned call still gets a real verdict from its local rerun.
   - **Also affected:** any pytest or vitest run that fails before it writes its file.
   - **Evidence:** `internal/gatecli/farmattempt.go` (`EndNoResultsFile` case), `internal/gatecli/farmresults.go:85-91`, `lymnet/farmserve/runsession.go:109-117`, `internal/gatecli/nextest.go:20`. `internal/gatecli/junitcounter.go:63` shows that a local run keeps the exit code when the file is missing.
   - **Fix:** do not count a missing file beside a non-zero exit as a farm fault.

2. **MEDIUM, design, `internal/gatecli/farmfault.go:16`.** The shortage branch checks `record.Failed == 0` only, and that counts tests.
   - **Case:** one package fails to build, and the log holds "cannot fork" or "resource temporarily unavailable" anywhere, such as in another test's output. On a pinned call both attempts match, so a real build failure becomes a farm fault with no fixer.
   - **Evidence:** `resourceShortage` scans the whole log (`internal/gatecli/tierrun.go`, `failedOnShortage`). `stoppedOnSlicePressure`'s source at `tierrun.go:534` also checks `failedBeyondKills`, which sees package failures.
   - **Fix:** also require that no package failed for a reason other than the shortage.

3. **MEDIUM, design, `lymnet/farmserve/golangcachefault.go:34-36`.** The pattern matches `_cgo_\w+\.go` but not cgo's other generated Go files, `<name>.cgo1.go`.
   - **Case:** cgo writes those files with the same unchecked writes. A full root can leave one empty, which gives `vet: $WORK/b595/binding.cgo1.go:1:1: expected 'package', found 'EOF'`. That line is no match, so the entry stays and the failure is judged as the tree's.
   - **Goal text:** it asks to detect the failure in "a generated third-party cgo file".
   - **Evidence:** Go 1.26 `cmd/cgo/out.go:700`, `707-714`; `cmd/go/internal/work/exec.go:2975`.

4. **MEDIUM, design, `internal/gatecli/farmfault.go:16`, with `markRerun` in `internal/gatecli/farmroute.go`.** A pinned call's rerun that fails for a different farm-side cause than the first attempt is judged as a code failure.
   - **Case:** the first attempt has a cache fault, and the memory guard stops the rerun for slice pressure. `markRerun` sets `pressureStop` only when the first attempt was also pressured, and `crash` only when it also crashed.
   - **Result:** `noVerdict`, `shortage`, `crash` and `pressureStop` are all empty, so `unjudgedRuns.add` sets `judged` and a fixer runs. The Goal says such a case is "never handed to a fixer".

5. **LOW, design, `lymnet/farmserve/cachefault.go:112-128`.** When dropping entries fails, only a warning is logged, and the result still carries `CacheFault`.
   - The caller then prints "whose entries the farm has dropped" (`internal/gatecli/farmattempt.go`, `EndCacheFault` case), which is false.
   - A failed `dropWrittenSince` also skips `dropDamaged`.

6. **LOW, design, `internal/gatecli/run.go:278-286`.** `closeHalted` prints the unjudged line only when the halting run is itself a farm fault.
   - **Case:** tier0 ends as a farm fault and the call goes on. Tier1, barred to this machine, then halts because no slot could be acquired.
   - **Result:** no farm fault line is printed, but the log holds the failure report and tier0's failing summary line. `failedWithNoFailingRun` returns false and Finalize spawns a fixer, though no run judged the code.

**Tool calls**
- Go's cgo and go-build sources: my context held only the `_cgo_import.go` writer, not the `.cgo1.go` one.
- `budgetRuns.add`, `noVerdictResult`, `markToolchainCrash`, `acquireSlot`, `runnerCrash`, `stoppedOnSlicePressure`: callees of the changed branches whose bodies I lacked.
- `farmResultsFile.complete`, `resultsFileChunks` and the JUnit counters' exit handling: needed to run the missing-file case.

I created no throwaway repository.
