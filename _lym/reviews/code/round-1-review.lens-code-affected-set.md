```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what else reads or describes it, and flag any of those the diff leaves wrong.

**Per change, the set found, covered or not**

- **`testcost.Counts.Kernel` / `KernelCounts` / `Add` / `Lower`, and the `kernel` key in the cost line**
  - Users: `testcost.Parse` (sole parser per PATTERN-sole-parsers, unchanged and tolerant), `Cost.Add` (covered), `gateslot.lowerCounts` (covered), `costkit.Snapshot` (covered).
  - `gatecli` `latestCost` / `packageCostRow` embed `testcost.Cost` and `TierBaseline`, so the key flows through on its own (covered). `report_test.go` decodes `package_costs` into its own struct and is unaffected.
  - `reportengine/timingspans.go:447` builds an unrelated `SleepSeconds`, not affected.
  - No stencil or spec under `_bolt/_lym/{stencils,specs}` names the cost-line fields, and no other doc names `package-baselines.json` or `tmux_servers` (grep found only the new research report).
  - Doc claims about load: the `testcost` package doc, the `KernelCounts` doc and the `costkit` package doc. Not covered: see finding 1.
- **`package-baselines.json` gains `kernel` under `counts`, and `gate report` `package_costs` carries it**
  - Covered by `gateslot/baseline.go` doc comments, `gatecli/doc.go:883` and `ratchet.go`'s comment that the ratchet does not judge the kernel counts.
  - PATTERN-tolerant-records holds: the `kernel` key is omitempty and nil-tolerant.
  - The `report.go:56` help line does not mention kernel counts. It is not wrong, so no finding.
- **`costkit` becomes a child subreaper on Linux (`Start`), stops reaping at `Report`, and locks the main goroutine in `init`**
  - Callers: `tmuxkit.Main` (Start → Report → `afterRun`). `runCheckingGitEntries` and `snapshotProcesses` fork nothing on the main goroutine. In `lymbin` and `crosscompile_test`, `DiscountBuild` is covered and the build is waited synchronously.
  - TestMains that start children before `tmuxkit.Main`: neither `testcover` nor `gatecli`'s integration test starts a background child on the main goroutine (covered).
  - After `Report`, `afterRun`'s sweep kills the servers. Their zombies are no longer reaped, but `leftovers` skips them because a zombie gives no argv (`tmuxkit.go:285-298`), so this is covered.
  - Rule docs updated: `PATTERN-child-processes`, `PATTERN-test-isolation` and `PATTERN-test-speed` (covered). The `PATTERN-test-isolation` sentence is partly inaccurate: see finding 2.
  - `costkit`'s statement that it starts no process (Testkit Invariant) still holds.
- **`/proc/&lt;pid&gt;/stat` state parsing in `costkit` (`processState`) and the test's `awaitZombie`**
  - `internal/proc` already parses stat, with a zombie flag in `ListStats` / `StatEntry` and an unexported `statFieldsAfterName`. Not reused: see finding 3.
- **The research report and its README entry**
  - The preamble keys match the index's preamble rule (date, commit, by, status, outcome), and the outcome text in the index entry matches the preamble (covered).
  - The figures in commit `82ef2c1`'s message (1.084, 1.285) match the report's table (covered).
- **Commit messages and departures:** there are no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. Commit `7d8346fe` describes the pidfd design that `b98aee88` replaced; that is history, so no finding.
- **Declared PATTERN changes:** the directive renders none, so there is nothing to check.

**Findings**

1. **LOW, consistency.**
   - **Location:** `internal/testcost/testcost.go` (the `KernelCounts` doc comment, "unlike CPU time they hardly rise with the machine's load") and `internal/testkit/costkit/costkit.go` package doc ("which hardly rise with the machine's load").
   - **Problem:** the diff's own study says the opposite for two of the eight counts. Involuntary switches varied 2.661× and major faults 2.233×, against CPU time's 1.285×, and the study concludes they "move with load as CPU time does, or more".
   - **Evidence:** `docs/research/speed/kernel-count-spread-2026-12-18.md:84-88` (diff 002, lines 84-88). The `testcost` package doc's "do not depend on the machine or its load" now covers these counts too.
   - **Fix:** narrow the claim to the counts it holds for, or drop it.
2. **LOW, consistency.**
   - **Location:** `pattern/PATTERN-test-isolation.md:100-101`.
   - **Problem:** it says the binary is a subreaper "for the length of its life, so a daemon a test starts is reaped by the binary once it exits, rather than by init". That holds only until `Report`. `stopReaping` stops reaping there, and an orphan that exits later, such as a server killed by the sweep, stays a zombie until the binary exits.
   - **Evidence:** the `stopReaping` doc comment, `kernel_linux.go` (diff 006, lines 247-255), and `tmuxkit.Main` calling `afterRun`/sweep after `Report` (`tmuxkit.go:169-173`).
   - **Fix:** bound the sentence to the measurement, as `PATTERN-child-processes`' added text already does.
3. **LOW, consistency.**
   - **Location:** `internal/testkit/costkit/kernel_linux.go` `processState`, with the constants `procDir`, `statFile` and `zombieState`; and `kernel_linux_test.go` `awaitZombie`.
   - **Problem:** this is a second and a third parser of `/proc/&lt;pid&gt;/stat`'s state letter. `internal/proc` already owns that parse: `statFieldsAfterName`, and `ListStats` with `StatEntry.Zombie`. `tmuxkit` and `lymbin` already import `internal/proc`.
   - **Evidence:** `internal/proc/proc_linux.go:159` and `337-362`.
   - **Fix:** export a one-pid state read from `proc` and use it in both places. The test also repeats the `"/proc"`, `"stat"` and `'Z'` literals that the kit names as constants.

No throwaway repositories were created.

Tool calls:
1. Grepped `PATTERN-sole-parsers`, `PATTERN-leaf-packages`, the Testkit Invariant and `PATTERN-code-conventions` for `/proc` and `costkit` rules; the manifest lacked those background files.
2. Read the sole-parsers list, looked for the Testkit Invariant, and found the existing `/proc` constants; I needed to know whether a stat parser already owns the format.
3. Grepped `Counts` field constructors, zombie handling and docs that name the cost fields; this was the affected set outside the diff.
4. Read `internal/proc`'s stat functions and their importers in testkit; this confirmed the duplicated parser and that testkit may import `proc`.
5. Read `tmuxkit` `afterRun`, `leftovers` and `sweep`; I needed to check how zombies left after `Report` affect the leftover check.
