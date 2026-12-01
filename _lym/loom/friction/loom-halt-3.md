loom halted blocked at Darn-Write

```
# Stop: one link per test call needs a config change, not code This change makes no repository change. The existing `covers` setting of a test tier (`internal/gateslot/tiers.go`) already lets one tier's run stand in for the lower tiers. A call drops a covered tier it lists, and `tiergate` accepts a range in `LYM_TEST_TIER`, so the covering tier runs one `go test` and links each package's test binary once. ## The config edit The hub's `gate.yaml`, which lives outside this repository, carries the edit: - `tiers.tier1`: `covers: [0]`, `LYM_TEST_TIER: 0-1`. - `tiers.tier2`: `covers: [0, 1]`, `LYM_TEST_TIER: 0-2`, command `go vet {targets} && go test -json {test_targets} {args}`, and `-timeout=20m` in its `GOFLAGS`. A call that lists tiers 0 and 1 runs tier1 alone, and one that lists tiers 0 to 2 runs tier2 alone: one link per package instead of two or three. A call that lists tier0 alone keeps tier0's test result cache, so a link the cache already skips is not counted as saved. The `LYM_TEST_TIER` values must be plain YAML scalars (`0-1`, or `"0-1"` with one level of quotes). A value written as `'"0-1"'` carries the quote characters into the test binary, `tiergate` cannot parse it, and every test of that tier fails. The hub's file now holds the plain values. ## Design decisions - Config only, no conditional `covers` in code.   Merging tiers has small costs: a direct tier1 or tier2 call also runs the lower tiers' tests of its packages,   and a merged run reports under its top tier, takes that tier's timeout and slots, and runs tier0's tests with `-count=1`.   A `covers` that applied only when the call also lists the lower tier would avoid those costs,   but it would change `gatecli/tierrun.go`, which other work in flight also changes, and nothing shows the costs are worth it. ## Way forward Nothing to land. Close the task once the hub runs green with the edited `gate.yaml`. ## Merge danger **Door:** two-way **Blast radius:** none; way forward: record the answer with "lym loom decision add", then run "lym loom resume"; once the task's scope is closed, file the call instead as a board note for a new task with "lym board upsert" and kind note, titled "Decision for <slug>: <call>" and saying the scope is closed, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 8
trace_file: /home/knatte/Code/loomyard-LYMHUB/one-link-per-gate-call/.lym/logs/trace-20261201T084401Z-58eba254abf8862f-3340564.log

history:
- Preflight / done / 2026-11-30T19:40:07Z
- Record-Write / done / 2026-11-30T19:40:08Z
- Drift-Baseline / skipped / 2026-11-30T19:40:09Z
- Drift-Await / skipped / 2026-11-30T19:40:09Z
- Drift-Expect / skipped / 2026-11-30T19:40:09Z
- Darn-Write / stuck / 2026-11-30T19:44:05Z
- Darn-Write / goto / 2026-11-30T19:44:38Z
- Darn-Write / stuck / 2026-12-01T08:44:00Z
