```yaml
lens: interactions
outcome: reported
```

Task: review how the record's decisions interact with each other, and check each acceptance criterion against the decisions it touches.

**Pairs checked**
- D1 × D9 (both act on the lock re-exec wait): held. D1 moves the rule into a pure function and D9 drives it through injected fields. With the real-lock subtests gone, the lock package's own probe-grace behaviour falls to D6's lower-package clause.
- D1 × D5 (both affect battencli classifications): held. D5's cuts rely on D1's rows for catch-up errors and dobby slot and park classification.
- D1 × D6: held. Deleting a test depends on a D1 row or a kept flow existing.
- D2 × D3: held for battenshed and for dobbyengine's in-package flows. See F1 for the external-package flow.
- D2 × D4: broken (F1).
- D2 × D7: broken (F2).
- D3 × D7, battencli: broken (F2).
- D2 × D8: held. D8 deletes unused fakes and D2 gathers the rest into the rig.
- D4 × D10: broken (F3).
- D5 × D10 and the D5 criterion (both name a before figure): broken (F4).
- D6 × D7: held. D7 guards are excluded from deletion and the other tests in their files go through D6.
- D8 × D3: held for dobbyengine and battenshed. battencli is not covered (F2).
- D1 × the "behaviour unchanged" constraint × the ratchet constraint: held. Moving rules out of `innerrun.go`, `wire.go` and `arm.go` only shrinks them.
- D9 × D9's criterion (0 sleep seconds): held, as long as the kept loop flow uses no real timer.

**F1 — MEDIUM — D2 and its criterion against D3/D4 (knockoff_relay)**
- The D2 criterion says no other `_test.go` file of the package declares a harness or fake type.
- `internal/dobbyengine/knockoff_relay_test.go` is `package dobbyengine_test` and declares `type quietCreel struct{}`.
- It reaches the pass harness through `export_test.go`, which declares `type OperatorHalt struct` in `package dobbyengine`.
- D3 and D4 keep this flow. An external-package test cannot see an internal `rig_test.go`, so either `export_test.go` stays as a second support file or the flow moves into `package dobbyengine`.
- The record picks neither, so the D2 criterion fails as written.

**F2 — MEDIUM — D7 against D2, D3 and D8 (battencli)**
- `TestBattenDriverDeps`, which D7 keeps, calls `newFakeReceiver(t, nil)` (`internal/battencli/driverdeps_test.go:40,252`). That fake is declared in `run_test.go`.
- D3 says battencli's `tier0` tests keep only pure tables and guards, which drives `run_test.go`'s verb tests out.
- D2 names battencli's only rig as the `tier1` flow rig file. D8 permits reused standing fakes only for dobbyengine and battenshed.
- So the fake the kept guard needs has no permitted home. Either it stays in a second support file, which breaks the D2 criterion, or it moves into `flowrig_integration_test.go` beside the hub templates, which D8 does not allow for battencli.

**F3 — MEDIUM — D4 against D10**
- D4 moves dobbyengine's only two `tier1` tests to `tier0`. The package then holds no `tier1` test, so no `tier1` run starts its binary and `package_costs` gets no new `tier1` row.
- D10 requires an after figure "from a gate run of this change that ran the whole package" for every package's `tier1` git calls.
- For dobbyengine no such run exists. The record should state that a package with no `tier1` test reports 0 and why.

**F4 — LOW — D10 against the D5 criterion and the measured constraint**
- D10 takes before figures from the merge base. The D5 criterion and the constraint pin 5462, the latest run of 2026-12-19.
- `git-reads-in-process` and `loomcli-pair-beam-git-cut` are in flight and cut git processes. If either lands first, the merge-base figure differs from 5462.
- The criterion and D10 can then disagree on the baseline battencli must beat. Comparing against D10's merge-base figure in both places fixes it.

Tool call:
- One grep of `internal/battencli/driverdeps_test.go`, `internal/battencli/wire_seams_test.go` and the dobbyengine knockoff_relay, export and stallchain test files, for package clauses, type declarations and fake use. My context had only the explorers' summaries, not the actual package clauses or which fakes the kept guard uses.
