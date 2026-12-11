```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked every caller, test, doc and rule that reads it.

**Per change, the set found and whether it is covered**

1. **`treeStore.held` replaced by `joinLease` and `leaveLease`, `active` replaced by `leases` and `broken`.** Covered.
   - `connection.answerLease` (`connection.go:353`) now calls `joinLease`. Every path that ends a granted lease goes through `endLease` and so through `leaveLease` (`connection.go:370`, `:448`, `:471`): `answerLease` when cancelled, `endRun`, `cancelRun`, and the connection teardown that calls `cancelRun` (`connection.go:105-110`).
   - A lease that was never granted has a zero `dir`, and `endLease` returns early on it, which matches the missing `joinLease`.
   - The trim's tree store removal (`trim.go:280-281`) runs only while no run holds slots (`scheduler.go:133-141`, `doc.go:134`). `leaveLease` always runs before `sched.release`, so a trim never finds a lease counted.
   - The `held()` reader moved into `treestore_integration_test.go`, as PATTERN-test-only-code requires.
   - `farmserve/doc.go:232-235` is updated. `doc.go:140` ("names the trees the hub's tree store holds whole") still holds.
2. **`markHeld` now writes the list through `fsx.AtomicWriteBytes`.** Covered.
   - The temp file sits beside its target, which PATTERN-lym-files allows: its "Temp root" section bars only the system temp directory.
   - `treeStoreItems` counts it like any other file.
   - `fsx` is already imported by `serve.go:260`.
3. **`resultsFileChunks` refuses anything but a regular file.** Covered.
   - Its one caller is `runsession.go:153`.
   - The `run` doc (`runsession.go:119`) and `farmserve/doc.go:250` are updated.
   - The test's link row is renamed, not loosened: a link to a file outside the run directory is still a link, so it is still refused.
   - The FIFO helpers sit in `_test.go` files.
4. **`farmwire.ResultsBufferBytes` added; `RunBufferBytes` now bounds output frames only.** Covered.
   - Readers: `relay.go:232`, `relay.go:235`, `relay_test.go`.
   - `farmlisten/doc.go:119-121` is updated.
   - No other doc describes a single per-run buffer: I searched `farmwire/doc.go`, `gateslot`, `farmkit`, `docs/` and `pattern/`, and none mentions the bound.
   - The `ResultsBufferBytes` doc comment (`mux.go:10-12`) says a whole encoded results file fits. It does: about 32 MiB × 4/3 plus JSON is roughly 43 MiB, under 64 MiB.
5. **`testRequest.farmDependencies` and `defaultFarmDependencies` added.** Partly covered.
   - The production sites that build a `testRequest` (`cli.go:126`, `rungate.go:30`, `redfirst.go:127`) set `farmGrace` and `farmSetup` but not `farmDependencies`. The zero value takes the default, so this is consistent.
   - The new contract lines in `farmattempt.go:492-493` and `farmdoc.go:200-201` are not borne out by the extra-language caller in `farmattempt.go:546-552` (finding 1).
6. **Commit messages.** Covered. All four commits carry a `Root-Cause:` trailer that names the defect the commit fixes. There is no `Pattern-Departure:` trailer and no `Loosened-Check:` trailer, and none is needed.
7. **Declared PATTERN changes.** None are declared, so there is nothing to land.

**Findings**

1. **MEDIUM, consistency — `internal/gatecli/farmattempt.go:546-552`, with `internal/gatecli/farmattempt.go:492-493` and `internal/gatecli/farmdoc.go:200-201`.**
   The new doc lines say an attempt whose dependency gathering passes the bound falls back and runs the tier here.
   The extra-language loop uses the same `dependencyCtx`. When the deadline passes there, each group's error is only logged and the loop moves on, so the run goes to the farm without that language's dependencies instead of falling back.
   Evidence: `farmattempt.go:547-551` logs and continues; `farmdoc.go:201` reads "an attempt that passes it runs the tier here". Either the loop needs the same deadline check the run's own language gets at `farmattempt.go:537-539`, or both doc lines need to say what happens to an extra language.

No throwaway repository was created.

**Tool calls**
1. A grep of the docs (`farmwire/doc.go`, `gateslot`, `farmkit`, `docs/`, `pattern/`) for a single-buffer description, the farmserve doc's tree store lines, `fsx` imports in farmserve, and the `testRequest` construction sites. My context did not hold these files.
2. `scheduler.go:120-180` and `farmserve/doc.go:114-142`, to check whether the trim's tree store removal can run while a lease is counted. My context had only the trim's item removal, not when the scheduler runs it.
3. `pattern/PATTERN-lym-files.md`'s temp rule and `serve.go`'s `fsx` use, to judge the new `AtomicWriteBytes` temp file. My context did not hold the pattern file.
