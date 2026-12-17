```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fix carried out (lens fix-proposal).

No BLOCKING or MEDIUM findings. All four below are LOW, and each rests on reading the changed code in context, not on a run.

1. LOW, F13, `internal/gatecli/baselineraise.go` (the refusal of a leading `.` or `/`): the proposal leaves the same defect open for a bare relative path.
   - `lym gate baseline raise internal/gatecli --reason x` passes both prefix checks, so `RaiseBaselines` stores a key that no package has and the command answers ok.
   - The real `github.com/.../internal/gatecli` baseline stays.

2. LOW, F8, `costFlags` in `internal/gatecli/emptytier.go`: the proposed list misses the other words that switch coverage on.
   - `-- -coverprofile=c.out` (also `-covermode` and `-coverpkg`) makes `testFlagName` return a name outside `count, race, short, cpu, cover, msan`.
   - The ratchet stays on for an instrumented run, which can fail a package that did not change on CPU time.

3. LOW, F3, `confirmed` in `internal/gatecli/ratchet.go`: a re-run on a different host clears a CPU rise it never judged.
   - `rerunOnFarm` falls back to local slots, so the first run and the re-run can be on different machines.
   - `overruns` judges CPU only when the baseline has `CPUSeconds[rerun.host]`. Without it, the CPU measure is absent from the second result and is dropped.
   - The notice line then says "its re-run came in within it", although CPU was not compared.

4. LOW, F2 with F9, `addMeasurement` (`ratchet.go`) and `RaiseBaselines` (`baseline.go`): raising a package that always has a host skip leaves it with no baseline for good.
   - The parent's tier1 run printed a skip in `internal/gatecli` (`TestNextestJUnitContract`: cargo is not on PATH), so on this machine that package is left out of every measurement in any tier that runs that test.
   - A raise drops its baselines in every tier, and no landing can set them again in those tiers, even after the rise lapses.
   - The F2 bound in `doc.go` says such a package gets no baseline from the host. Neither it nor the raise help says a raise erases an existing one that cannot come back.
   - This also applies to farm-run finalize calls for packages whose tests skip inside a farm run.

I made no tool calls and created no throwaway repositories.
