```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the affected set found:**

- **`runProbeUntilStarted`: retries until start or ctx end, ceiling 1 s; `probeBusyAttempts` removed.**
  - Callers: `probe` (`update.go:434`), whose 2-minute ctx bounds the retries.
  - Docs: the farmserve `doc.go` paragraph is updated in the diff. Covered.
  - Test: `update_integration_linux_test.go:188-264`, updated. Covered.
  - No other doc, PATTERN background or stencil names the five attempts or "a few times"; the grep found only unrelated `docs/research` bench data. Covered.
  - Daemon-wakeups rule: bounded by 2 min, so outside "unbounded". Covered.
- **`lymfarm serve -test-backoff`; `Backoff` moved from `serve` into `serveOptions`.**
  - Readers: `serveCommand` (main.go:144), and `probeCommand` (main.go:171), which parses the server's own args, so the flag parses in a same-build probe.
  - Package doc flag list at main.go:59 is updated.
  - Test callers: `farmrun_integration_linux_test.go:218` and `farm_integration_linux_test.go:274` pass the flag.
  - `serve_test.go:180` still sets `DefaultBackoff()` itself.
  - Covered, except the rule noted under finding 1.
- **`farmlisten.Options.DrainWait`, `TestWaitEnv`, `TestWait`.**
  - Readers: `gatecli/farm.go:172` and `gatecli/pair.go:458`.
  - Docs: farmlisten `doc.go` and gatecli `doc.go` are updated.
  - Env-name rule: `envconfig.ReservedPrefix` "LYM_" (`internal/envconfig/config.go:34`) is consistent, since operators cannot set it through env.yaml. The `callEnv` scrub clears inherited `LYM_*` and then appends the value, so the last entry wins. Covered.
  - Rule document `pattern/PATTERN-daemon-wakeups.md`: its list entries for the drain wait (`internal/farmlisten/drain.go`), the dial loop (`internal/farmserve/dial.go`) and the pair's drain wait (`internal/gatecli/pair.go`) still describe the production values, which the diff keeps. The rule's "The rule" section is left contradicted; see finding 1.
  - Guard `cmd/lym/daemonwakeups_test.go:43,72,75` lists all three files. The diff adds no sub-second literal to them, so the guard passes and review must catch the computed sub-second period (the background's "Bound" section says so).
- **gatecli test env plumbing (`farmWaitEnv` in `pair`, `callEnv`, `replaceTheListenerAfterItsActiveRun`).**
  - Other `lym` calls in the package: `pair_integration_linux_test.go:486` runs `gate farm pair` without the value, but its listeners record no active run and are ended at once, so no drain wait applies. `farm_integration_linux_test.go:77,92,256` start no drain the flows wait on. Covered.
- **Commit messages and departures.** No `Pattern-Departure:` trailer is in the range. `8dfba8a5c`'s `Root-Cause:` names the count bound that the update.go hunk removes. Covered.
- **Declared PATTERN changes.** The directive declares none, so nothing applies.
- **Stencils.** The diff touches none, so nothing applies.

**Findings**

1. **BLOCKING, design.**
   - **Location:** `internal/farmlisten/drain.go:66-74` and `internal/gatecli/pair.go:457-459`, which read the value `internal/gatecli/farmrun_integration_linux_test.go:58` sets; `cmd/lymfarm/main.go:238-240` with `internal/farmserve/dial.go:114-121`.
   - **Summary:** The test waits break `PATTERN-daemon-wakeups`.
     - It sets a one-second floor: "Any periodic wake is at least one second apart. A configured interval below the floor is floored with one Warn".
     - It also says: "A test that wants a fast loop injects a clock or a timing struct, never a sub-second configured value".
     - `DrainWait`, `LYM_FARM_TEST_WAIT` and `-test-backoff` accept any positive duration without a floor. The 100 ms value the flows pass makes three listed unbounded waits wake every 100 ms: the listener's drain read, the pair's drain wait and the server's dial loop.
     - `DrainWait` also replaces the drain's "never within a second of the previous read" floor.
     - The decision record asks only for "short waits" through a flag or environment value. Flooring at one second, with a Warn, would satisfy both, so the record and the rule do not conflict.
   - **Evidence:** `pattern/PATTERN-daemon-wakeups.md`, "The rule" section (One-second floor; A test never waits out an interval) and its "Bound" section, which leaves computed sub-second periods to review.

The lens found no other member of the affected set left wrong.

Tool calls:
1. Grep over docs, rule files and code for prose about the probe retry, the lymfarm test-flag lists and env-variable lists. The manifest held only the diff's own docs.
2. Grep of the PATTERN gate-farm, test-isolation and test-speed backgrounds for farm-wait prose, and of the `daemonwakeups_test.go` declared file list. The manifest lacked that guard's list.
3. Read of `pair_integration_linux_test.go:470-495` and the `lym` calls in `farm_integration_linux_test.go`, to check package callers that run without the test wait. These are outside the diff and the manifest.

No throwaway repositories were created.
