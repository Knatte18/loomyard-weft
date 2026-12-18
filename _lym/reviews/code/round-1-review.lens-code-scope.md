```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the goal points of the decision record's `## Goal`.

**Decisions.** The answer key is the decision record alone. It has no plan and no `Added after Discussion` entries, so the decisions are the goal points of the board entry:

- **G1.** costkit adds the kernel counts: `rchar`, `wchar`, `syscr` and `syscw` from `/proc/self/io`, and minor and major faults and voluntary and involuntary switches from `getrusage(RUSAGE_CHILDREN)`.
- **G2.** The test binary becomes a child subreaper through `PR_SET_CHILD_SUBREAPER`, so a daemonized child is reaped and counted.
- **G3.** The `lym test cost:` lines, `package-baselines.json` and `lym gate report`'s `package_costs` carry the new counts.
- **G4.** CPU time stays a count compared on the same machine only.
- **G5.** One package's tier2 runs ten times on Neve with `--host local`, at most once more if a run fails. Each count's spread is reported beside CPU time's, under `docs/research/`.
- **G6.** The new counts are recorded and reported, not gated, until their spread is known.

**Per change:**

- **C1.** `testcost.KernelCounts`, `Counts.Kernel` (json `kernel`, omitempty), `KernelCounts.Add` and the `Cost.Add` hunk (`internal/testcost/testcost.go`): traces to G1 and G3.
- **C2.** `KernelCounts.Lower` and `lowerCounts` gaining `Kernel` (`internal/gateslot/baseline.go:282`), with the `TierBaseline` comment: traces to G3. The baseline record must carry the counts, and the record's existing lowering rule then forces a lowering rule for them.
- **C3.** `kernelCounts()` in `kernel_linux.go`, with `Snapshot` setting `Kernel`: traces to G1.
- **C4.** `discountBuildKernel` and the `DiscountBuild` hunk: forced by C3.
  - `RUSAGE_CHILDREN` takes in the reaped `go build` children that `DiscountBuild` already exists to keep out of a run's cost.
  - Extending that existing contract to the new child counts follows from G1. It adds no new behaviour.
- **C5.** `init`'s `LockOSThread`, `startReaping`, `stopReaping`, `reapAdoptedOrphans`, `mainThreadChildren` and `processState`, with the `Start` and `end` hooks: traces to G2.
  - The goal says the daemon is "reaped and counted", so it asks for a reaper as well as the `prctl`.
- **C6.** `kernel_other.go`: forced by C3 and C5, since a non-Linux build must compile.
- **C7.** `kernel_linux_test.go`, `kernel_other_test.go`, the `costkit_test.go` hook and header, and the `baseline_test.go` subtest: forced tests of C2, C3 and C5.
- **C8.** The `gatecli/doc.go:883` line and the `gatecli/ratchet.go:35` comment: trace to G3 and G6. `costCounts` stays unchanged, so the new counts are not gated.
- **C9.** `docs/research/speed/kernel-count-spread-2026-12-18.md` and its `docs/research/README.md` index entry: trace to G5.
  - The report has ten tier2 calls of `internal/reedengine` on Neve with `--host local`, a spread table with CPU seconds as a row, and a location under `docs/research/`.
  - The index entry is forced by the research-preamble rule.
  - The two earlier calls on an older kit build come before the ten and are excluded from them. They are development runs, not reruns inside the measurement, so the ten-plus-at-most-one bound is not exceeded.
- **C10.** The `pattern/PATTERN-child-processes.md`, `PATTERN-test-isolation.md` and `PATTERN-test-speed.md` background edits: forced by C5 and C1.
  - Child-processes said "No lym process is a child subreaper." without exception.
  - Test-isolation and test-speed describe what `Main` measures and what the cost line holds.
  - `PATTERN.md` itself is untouched, and this round's directive declares no PATTERN changes.

**Per decision:**

- **G1:** built by C1, C3 and C4, with C6 and C7.
- **G2:** built by C5, with C7 and C10.
- **G3:** built by C1 and C2, with C8.
  - The cost line carries the counts through `json.Marshal(Snapshot())`.
  - The baselines carry them through `TierBaseline.Counts`.
  - `package_costs` carries them through `packageCostRow.Baseline` (`*gateslot.TierBaseline`) and `latestCost`, which embeds `testcost.Cost`.
- **G4:** built by leaving CPU time alone, which needs no change. The per-machine `CPUSeconds` map is untouched, and no kernel count is tied to a machine or compared to CPU time.
- **G5:** built by C9.
- **G6:** built by C8, since `costCounts` has no kernel entry, and by the comments in C2 and C10.

**Findings:** none. Every change traces to a goal point or is forced by a traced change, and every goal point has changes that build it.

Throwaway repositories created: none.

Tool calls: none. The diff pieces, the decision record, `ratchet.go`, `report.go` (`packageCostRow` and `latestCost`), `baseline.go` and the pattern backgrounds were already in the inherited context.
