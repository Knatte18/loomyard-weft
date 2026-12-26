```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**List: change → affected set**

1. **`LeaseAnswer.CPUs` replaces the Hello's thread count for run sizing.**
   - Covered: `runFarm` and its three routes in (first attempt, peer rerun, budget re-run on the farm), `followUpLease.Answer`, the listener relay (`accept.go`, `lease.go`), `farmwire/doc.go`, `farmdoc.go`, `docs/gate-farm.md` and `pairing_test.go`.
   - Not covered: four texts still name the machine's thread count (finding 1).
2. **`RunResult.CPUs` and `RunRecord.FarmCPUs`.**
   - Covered: `runFarmAttempt`, `measurement`, `judgeCosts`, `runlog.go` and the live farm test. The relay decodes the result into the same type.
3. **`Options.CPUs` and `runSession.cpus`.**
   - Covered: `serveOptions`, the nil default in `Run`, `startRun`, `connectionOn` and `newLeasedSession`. `internal/farmlive` passes no `CPUs`; the default applies if it serves through `Run`.
4. **`TierBaseline.CPUCounts` and `Measurement.CPUs`.**
   - Covered: folding, `RaiseBaselines` (drops the whole entry), `lym gate report` (renders the whole baseline), both `doc.go` files and `PATTERN-test-speed`.
   - `CPUSource` and the `cpu_counts` docs do not match one path (finding 3).
5. **`CostNotices` now also holds lone CPU rises.**
   - Covered: the field doc, `checkCosts` and `budgetdoc.go`. My search found no production reader outside `ratchet.go` that assumes an untouched package.
6. **`ParseCPUs` exported, with new refusal wording.**
   - Covered: both callers. No test asserts the old wording.
7. **The host script's root command, and revision 8.**
   - Covered: `docs/gate-farm.md`, `PATTERN-gate-farm`, `peerengine/doc.go`, `peercli` help and `checkHostStartsNoWSLUnasked`.
   - Not covered: `PATTERN-daemon-wakeups` (finding 2).
8. **Runner start allowance.**
   - Covered: `farmserve/doc.go`, the tests that wait for an overdue runner, and the caller's two-minute setup allowance.
9. **PATTERN and commit messages.**
   - The directive declares no PATTERN changes. Both `pattern/` edits match the code. No commit carries a `Pattern-Departure:` trailer, and I found no difference that needs one.
   - The `Loosened-Check:` trailer names the check and a measured cause.
   - No stencil changed.

**Findings**

1. **LOW, consistency, `internal/gateslot/template.yaml:100`.** The operator-facing config comment says a tier with no entry "takes the farm machine's thread count". A run now takes the CPUs the lease names, which are fewer under gaming mode.
   - The same stale statement stands in `internal/gateslot/config.go:137`, `internal/gateslot/doc.go:149` and `docs/overview.md:1667`.
   - Evidence: `internal/gatecli/farmroute.go:339` and `internal/gatecli/farmattempt.go:398`. The diff updated only `farmdoc.go` and `docs/gate-farm.md`.
   - Fix: say in all four that it takes the CPUs the farm's runs may use as the lease is granted.

2. **LOW, consistency, `pattern/PATTERN-daemon-wakeups.md:227`.** The entry lists what a feed round on a farm spawns, and leaves out the new hold.
   - A change of the hold spawns `wsl.exe` to list the running distributions and `wsl.exe -u root` for `systemctl`. A failed hold repeats that each minute.
   - Evidence: `lymnet/peerengine/windowshost.go:262-273` and `:292`.
   - Fix: add the hold's spawns, at a change and each minute while it fails.

3. **LOW, consistency, `internal/gateslot/baseline.go:327`.** `foldCPU` gives a kept CPU time the count of a later, costlier measurement when it had none. The texts that describe `cpu_counts` are then wrong for that entry, and `cpu_source` names another measurement than the count came from.
   - Texts: `internal/gateslot/baseline.go:55`, `internal/gateslot/doc.go:203` in the diff's numbering ("when its CPU time was measured"), and `internal/gatecli/doc.go:898` ("at that measurement").
   - Whether the fold itself is right belongs to the correctness lens.

**Tool calls**

1. Searched docs, patterns and code for root-step and thread-count texts. The manifest covered only the files the diff touches.
2. Searched for readers of the setup revision, cost notices and gaming mode, which lie outside the manifest.
3. Read the feed entry of `PATTERN-daemon-wakeups` and searched for builders of the changed structs and users of `ParseCPUs`. None of these were in my context.
4. Read the farm section of `docs/overview.md` and searched for the remaining sizing texts. The first search had shown only one line of it.

I created no throwaway repository.
