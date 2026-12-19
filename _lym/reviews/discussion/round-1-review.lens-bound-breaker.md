```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guarantee and claim about existing code in the decision record.

**Claims attacked**
1. D1 rationale, "neither dobbyengine nor battenshed makes a git call": held. Their `package_costs` rows show 0 `git_calls` in every tier.
2. D4, the two dobbyengine tier1 tests "start no process and no git": held. The dobbyengine tier1 row shows processes 0 and git_calls 0, and grep finds no spawn, sleep or tier1 reason in either file.
3. D4, the battenshed child-process test re-runs the record write in a child: held (`execkit.Command(os.Args[0], ...)`, seamchild_linux_test.go:76).
4. D9, "production passes the lock package's probe grace, so behaviour is unchanged": **broken** (F1).
5. D9, "short waits and the package's injected clock": **broken** (F2).
6. D9, the deleted lock subtests' rules are covered by a flow that drives the fresh-start and re-exec refusals: **broken** (F3).
7. D9, the sleeping subtests "hold a real lock past a production wait" and make up the tier0 sleep: partly **broken**, folded into F2.
8. D9 criterion, fewer sleep seconds than 3: **broken** as a reliable measure (F4).
9. D10 and D5 criterion, hub copies counted as rig copy-helper calls in the source: **broken** (F5).
10. D10, the after figure comes from a whole-package tier1 run read with `--slug`: the slug filter holds, the whole-package check is **broken** (F6).
11. D2 criterion, "no other `_test.go` file of the three declares a harness or fake type": **broken** (F7).
12. D2, the external test files of battencli can live outside the rig: held. `deploy_integration_test.go` declares no type, and `gostatement_enforcement_test.go` is a source scan.
13. Constraints, the ratchet names `innerrun.go`, `wire.go` and `arm.go`: held (cmd/lym/filelength_test.go:28-30).
14. D10 before figures (battencli 5462, neve 14:49; 0 for the other two): held against `lym gate report`.
15. D8 bound, kept tier0 flows still use standing fakes: held.

**Findings**

- **F1 — BLOCKING, design, decision-record.md D9.**
  - **Summary:** The new fresh-start wait field can only be set "by production" in an out-of-scope file, or its zero value changes behaviour.
  - **Evidence:** The only production `dobbyengine.Deps` literal is in `internal/beamcli/dobbydeps.go:445`, and the record's Scope Out names `internal/beamcli` explicitly.
  - **Counterexample:** The change adds the field and leaves beamcli alone, as Scope demands. Production then passes 0, and `lock.AcquireWriteLockWithin(path, 0)` refuses a fresh start at once instead of after the 250 ms `lock.ProbeGrace` (internal/lock/lock.go:16, loop.go:392-402). That breaks "production behaviour does not change".
  - **Fix:** D9 states the zero default in-package, as `ReexecLockWait` does ("zero means ten seconds", loop.go:111, 394-397). Zero means `lock.ProbeGrace`, and no production caller changes.
- **F2 — MEDIUM, design, D9.**
  - **Summary:** The "injected clock" does not govern the lock wait, and most of the sleeping subtests do not wait out a production duration.
  - **Evidence:** `daemon.run` waits through `lock.AcquireWriteLockWithin` on real time (loop.go:402, lock.go:41-45). `Deps.Now` plays no part in it.
  - The re-exec subtests already inject `ReexecLockWait` (400 ms, 1 s, 3 s; loop_test.go:421, 442, 465, 520, 537). Their sleeps come from those test-chosen waits, the 500 ms goroutine sleep (loop_test.go:447) and `loopLockHoldTime` of 600 ms (loop_test.go:722). Making the fresh-start wait a field removes none of them.
  - **Fix:** Drop the clock claim, state that the waits are real and short, and give the rationale as test cost rather than `PATTERN-test-speed`'s production-duration rule.
- **F3 — MEDIUM, design, D9 (also against the Goal's "No rule is left untested").**
  - **Summary:** Deleting every sleeping subtest drops rules that only those subtests reach, and the new flow covers only the two refusals.
  - **Evidence:** The subtest "a re-exec whose record another dobby rewrites during the wait posts nothing" (loop_test.go:439-460) is the one test of `postRefusedReexec`'s suppress branch (loop.go:408-410).
  - "a re-exec takes a lock released after the probe grace and owes nothing" (loop_test.go:462-479) and "a record with this pid and no ticks reads as a re-exec, owes a full pass and gains the ticks" (loop_test.go:517-532) prove that a re-exec acquires the lock after waiting.
  - **Fix:** D9 names these rules as loop-flow steps, or says which kept test or D1 row holds each one.
- **F4 — MEDIUM, design, acceptance criterion D9.**
  - **Summary:** "Fewer sleep seconds than the 3 of 2026-12-19" is a sampled figure that moves without any change.
  - **Evidence:** The same `lym gate report` shows dobbyengine's tier2 baseline at `sleep_seconds` 3 and its newest run at 0 on the same tree. The PATTERN-test-speed background (lines 391-392) calls the sleep time sampled.
  - **Fix:** Name a deterministic check instead, such as no subtest's lock wait over a stated bound, or state the figure with its noise floor.
- **F5 — MEDIUM, design, D10 third bullet and acceptance criterion D5.**
  - **Summary:** Counting the rig's copy-helper calls in the source does not count hub copies, so the criterion can pass or fail regardless of the copies D5 cuts.
  - **Evidence:** `TestHubCatchUpFlow_NamesTheBranchOrRefWhoseObjectIsEmpty` makes one hub copy per row from a single `copyRegistered` call inside its table loop (catchupflow_integration_test.go:442-447).
  - **Counterexample:** D5 replaces that table with "one hub case per kind mapping". That likely adds call sites, so the source count rises while the copies made at run time fall.
  - **Fix:** Count copies at run time (a counter in `copyHub` and `copyRegistered`, printed or asserted), or count call sites and multiply by their row counts.
- **F6 — LOW, design, D10 after figure.**
  - **Summary:** Nothing the record names shows that the `--slug` row came from a tier1 run of the whole package.
  - **Evidence:** A `package_costs` "latest" entry carries only counts, kernel figures, host and `measured`, with no scope or filter field. A filtered or carried run would look the same.
  - **Fix:** Name the evidence that the run covered the whole package, such as the gate call's test counts in `calls`, or the absence of a `--` filter on the recorded call.
- **F7 — LOW, consistency, acceptance criterion D2.**
  - **Summary:** The criterion is broken by a type the record leaves in place.
  - **Evidence:** `testmain_integration_test.go` declares `pairPushCounter` (lines 25-29), the counter behind the package's TestMain push seam. It is neither in the flow rig nor in the new tier0 rig, and D2 does not move it.
  - **Fix:** Name `testmain_integration_test.go` in the criterion's exceptions, or have D2 move the counter into the flow rig.

**Tool calls**
1. `internal/dobbyengine/loop.go` lines 402-445 and the hub copies in `catchupflow_integration_test.go`'s empty-object table: the context did not hold the lock refusal branch or where that table copies its hub.
2. The ratchet entries in `cmd/lym/filelength_test.go`, the production `dobbyengine.Deps` construction sites, and any tier1 reason in `stallchain_test.go` and `knockoff_relay_test.go`: the context lacked each of these.

I created no throwaway repositories.
