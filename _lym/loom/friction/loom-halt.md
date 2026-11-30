loom halted blocked at Darn-Write

```
# Link each test binary once per call: a config change, no code This change commits nothing to the repository. The saving it asks for comes from a hub configuration edit that has already been applied. ## Why no code A test binary was linked again for each test level a call ran: the levels ran as separate `go test` invocations over the same packages. Two mechanisms already present remove the repeated links: - `covers` on a level's config entry (`internal/gateslot/tiers.go`) lets one level's run stand in for lower levels.   A call drops a listed level that another listed level covers.   The package narrowing of `{test_targets}`, the guard step's coverage, the line that names levels not run, and the green records already count covered levels. - `tiergate` accepts a range such as `0-2` in `LYM_TEST_TIER`,   so one `go test` invocation runs the tests of every level in the range and links each package once. Level 0 already keeps its test result cache, so an unchanged package skips its link there. The edit only changes runs that still link. ## The configuration edit In the hub's `gate.yaml`: - `tiers.tier1`: `covers: [0]`, `env.LYM_TEST_TIER: 0-1`. - `tiers.tier2`: `covers: [0, 1]`, `env.LYM_TEST_TIER: 0-2`,   command `go vet {targets} && go test -json {test_targets} {args}`, and `-timeout=20m` in its `GOFLAGS`. Effect: a call listing levels 0 and 1 runs level 1 alone, and one listing 0, 1 and 2 runs level 2 alone, so each package links once instead of two or three times. A call listing level 0 alone is unchanged and keeps its result cache. ## Design decisions - A level covers lower ones whenever it runs, not only when the call also lists them.   A call naming level 1 or 2 alone therefore also runs the lower levels' tests of its packages.   A merged run reports under its top level, takes that level's timeout and slots, and runs level 0's tests with `-count=1`.   A covers that applies only when the call lists the lower level was not built:   these costs are small next to one link per package,   and that change would edit `internal/gatecli/tierrun.go`, which other work in flight also changes. ## Merge danger **Door:** two-way **Blast radius:** none; way forward: record the answer with "lym loom decision add", then run "lym loom resume"; once the task's scope is closed, file the call instead as a board note for a new task with "lym board upsert" and kind note, titled "Decision for <slug>: <call>" and saying the scope is closed, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/one-link-per-gate-call/.lym/logs/trace-20261130T194009Z-6acf17b4d7cb0095-2193365.log

history:
- Preflight / done / 2026-11-30T19:40:07Z
- Record-Write / done / 2026-11-30T19:40:08Z
- Drift-Baseline / skipped / 2026-11-30T19:40:09Z
- Drift-Await / skipped / 2026-11-30T19:40:09Z
- Drift-Expect / skipped / 2026-11-30T19:40:09Z
- Darn-Write / stuck / 2026-11-30T19:44:05Z
