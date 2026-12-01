```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced each function and branch the diff changes through concrete inputs.

- **`runTiers` (scope.go:152).** Input nil gives nil. Input `[0]`, where tier0 covers nothing, gives `[0]`. Input `[1]`, where tier1 covers 0, gives `[1,0]`. For an undeclared number the `cfg.Tier` error is skipped, which matches the loop it replaced in `skippedInside`. Correct.
- **`skippedInside` after the extraction (scope.go:138).** Numbers `[0]` and a tier1 guard inside give a left-out guard, the same as before. Correct.
- **`computeScope` card branch, `--gate card` without `--guards`, template key `tiers: [0]`.** `keptTiers` gives `[0]`, so `guardTiers` is `[0]`, `guardStep` is true and the stderr line reads "the guard tests of tier0". `scanGuards` keeps tier0 guards outside the listed tier0 packages and drops tier1 guards. Correct.
- **Same branch, key `[0,1]` where tier1 covers 0.** `keptTiers` gives `[1]` and `runTiers` gives `[1,0]`. Sorted and compacted that is `[0,1]`, and the line names "tier0, tier1". Correct.
- **Same branch, empty tier list.** `keptTiers` would give nil, so `guardTiers` would be nil, which means every tier. The case is unreachable: `gateslot/tiers.go:428` refuses a gate key with no tiers. An undeclared listed number still stays in `keptTiers`. Correct.
- **Same branch with `--guards`.** `guardTiers` stays nil, the step takes every guard test and the line reads "every guard test". Correct.
- **`--card` without `--gate`, or under `--gate batch`.** `ownOnly` is false, `guardStep` is true and `guardTiers` is nil, the same as before for these forms. Correct.
- **`scanGuards` filter (scope.go:797).** A nil `guardTiers` keeps everything. `[0]` with a tier1 guard skips it before the listed-package check. A guard whose package a listed run covers is still left to that run. The watched-guard drop then runs over the filtered set, and a scan error is returned as before. Correct.
- **Guard step plan for a card scope (tiers.go:209–257).** The scope is the go scoper only, because dotnet and none return earlier in `computeScope`. A tier0 group with a declared tier0 command holding `{args}` gives one guard run in `tier0.Dir`. When no guard is left, the step logs and runs nothing, so a missing guard leaves no gap. Correct.
- **Green carry of the new card guard run (green.go:488, 576).** A guard run never carries over an inert diff. Its pass is recorded with its own args and packages, so it cannot stand in for the batch gate's broader guard step. Correct.
- **Card stderr line ordering.** The line prints before `cardChanges` and `watchedSkip`, which can still refuse. The ordering predates the diff and only the wording changed. No new defect.
- **`linkcalls_enforcement_test.go` in `package fslink_test`.** The package's `TestMain` lives in `package fslink` and still wraps the external tests. `scankit`'s `startDir` is read at package init, before `TestMain`, so `Walk` with `Options{}` resolves the module root from `internal/fslink`. The `fslinkDir` exemption and `RequireFloor` behave as they did in `cmd/lym`. The fixture rows are unchanged. Correct.
- **Duplicate allowlist key for `docs/research/platform/seccomp-connect-probe/main.go:os.Symlink`.** It was carried over verbatim from the deleted file, so its behaviour is unchanged. No new defect.

Findings: none.

Tool calls:
1. `internal/gatecli/green.go` lines 480–500 and 560–600: my context did not show how a guard-step run is carried or recorded in the green record, which decides whether the new card guard run can wrongly satisfy a later gate.
