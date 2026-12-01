```yaml
lens: code-tests
outcome: reported
```

My lens is code-tests: for each behaviour the diff adds or changes, find the test row that would fail if it broke.

Per behaviour, the test that pins it:
1. `CopyExecutable` copies the content and leaves the destination executable. Pinned by every test that runs a copied binary: the farm rig's `lym` calls (`newFarmRig`, `farmrun_integration_linux_test.go:101`), `TestFarmPair`'s installs and its digest check of the kept farm server, the `InstallFarm` callers in `internal/farmserve`, and the `PutFirstOnPath` callers in webster and loomshed. Covered.
2. `copyExecutable` error paths (source missing, destination cannot open, copy fails). No test. These are test-support failures that end in `tb.Fatal`, so this is no gap.
3. `copyExecutable` holds the fork lock while the write handle is open, so no "text file busy". No deterministic test; the parallel farm tests exec copied binaries and would show it only as a flake. This is the guard `InstallFarm` had before, kept unchanged, so no new behaviour.
4. `PutFirstOnPath` and `InstallFarm` now stream instead of reading the file into memory. Same coverage as item 1; the memory saving has no test.
5. `treeBound.hold` waits until enough units are free and never hands out more than `heavyTreeUnits`. No test. A bound that does not bound, such as a `&lt;` flipped to `&gt;` or units never subtracted, passes every test.
6. `treeBound.hold` frees a test's units at cleanup. Pinned only by a hang: a missing release stalls the package once six units are held. No test fails with a message.
7. `treeBound.hold` takes no units for a test inside a holder. No test. Removing the skip deadlocks only when the units run out (for example `TestRunFarmAttempt`'s drains rows waiting under the parent's units), so it is not reliably caught.
8. Each test takes the right number of units (gate test 1, farm test 2). No test; it is call-site wiring.
9. `TestFarmRunMatchesLocal` waits for an empty farm before each farm call. This change is itself test code; it serves the existing host assertion at `farmrun_integration_linux_test.go:939`.
10. The extra output in the farm tests' failure messages (`farmrun_integration_linux_test.go:356,388,779,807`, `farmroute_integration_linux_test.go:248`). Diagnostics only; no test needed.

Findings:

- **LOW, design.** `internal/gatecli/heavytree_test.go:166`: the bound's own behaviour (items 5, 6 and 7) has no deterministic test. That is the cap of six units, the wait until units are free, the release at cleanup and the nested-test skip. If the cap broke, every test would still pass and the package's memory would climb back to the levels the record reports. A broken nested skip would show only as an occasional deadlock. A small parallel table test on `newTreeBound(2)` would pin all of it: assert literally that a third one-unit hold blocks until a holder's cleanup, and that a subtest of a holder returns at once. Evidence: `heavytree_test.go:151-194` is the whole implementation; no file of the diff and no existing gatecli test calls `newTreeBound` or `hold` directly, only through the heavy integration call sites.

No other findings from this lens.

Tool calls:
1. Listed `internal/testkit/lymbin/` and grepped the test callers of `CopyExecutable`, `InstallFarm` and `PutFirstOnPath` outside gatecli, to check whether lymbin's own tests or other packages cover the copy helpers. The manifest held only the gatecli callers.
