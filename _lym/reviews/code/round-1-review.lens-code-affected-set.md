```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I looked for what calls, reads, asserts or describes it outside the changed lines.

**Per change, the set found and whether it is covered**

1. **`RunMemoryCappedVia` renamed to `RunScopedVia`** (`internal/proc/memorycap.go`).
   - Set: the caller `internal/gatecli/child.go:92` and the tests in `internal/proc/memorycap_linux_test.go`, all renamed.
   - The allowlist reason at `cmd/lym/spawnobservability_test.go:67` is updated.
   - The docs `internal/proc/doc.go:58` and `internal/gatecli/doc.go:581,627` are updated.
   - A repo-wide grep finds no leftover `RunMemoryCappedVia`. Covered.
2. **`memoryScopeArgs` renamed to `scopeArgs`, now with `CPUWeight=1` and reordered properties.**
   - Set: the probe at `memorycap_linux.go:105` and `runMemoryCapped` at `:227`.
   - The fake starter in `internal/proc/memorycap_linux_test.go:327` skips to `--`, so the new argument order does not break it.
   - `RunMemoryCapped`'s users get the weight too: the `testcover` runner (`internal/testcover/runner.go:231`), used by `cmd/testtiming`. `internal/testcover/doc.go:15` stays true, since it names no weight.
   - The proc file header and doc are updated. Covered.
3. **New `runScopedPlatform` on Linux and Windows.**
   - Only `memorycap_linux.go` and `memorycap_windows.go` define the platform functions, and the existing `runMemoryCappedPlatform` has no third platform file either, so no build is left without a definition. Covered.
4. **`runTiedChild` now always runs through a scope, and `capKilled` holds only for a limit above 0.**
   - Set: the callers `internal/gatecli/build.go:51` and `internal/gatecli/tierrun.go:634`.
   - Its doc at `child.go:41-56` and file header are updated.
   - The nice test in `tierrun_spawn_test.go:332-405` still holds, since the niceness is set on the process group inside the scope.
   - The package doc at `doc.go:573-593` is updated. Covered.
5. **New `scopeStartRefusal` in the tier and build paths.**
   - Set: the doc of `runInvocations` at `tierrun.go:549-563`, which describes the memory_mb refusal only. See F2.
   - The doc of `runBuild` at `build.go:31-32` ("a refusal when the shell could not start") still reads true.
   - `PATTERN-refusal-way-forward` binds only `webster*`, `shed*` and `loom*` (`pattern/PATTERN-refusal-way-forward.md:3`), so its required reaching test does not apply to gatecli. The refusal does carry a `way forward:` clause. Covered, bar F2.
6. **What a tier with no `memory_mb` means: it now carries the verb's cgroup `memory.max`.**
   - Set: `internal/gateslot/tiers.go:59` ("0 leaves it uncapped"), `internal/gateslot/tiers.go:271` (the "no memory_mb for an uncapped tier" refusal) and `internal/gateslot/doc.go:93`.
   - `docs/overview.md:1010` stays true. See F1.
7. **The memory guard now counts a tier only at shared cgroup levels.** The bound is stated in `internal/gatecli/doc.go:623`. Covered.
8. **Repository rules.**
   - No declared PATTERN changes, and no `pattern/` entry describes gate nice values or scopes.
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers appear in the range, and none is needed.
   - No stencil changes. Covered.

**Findings**

- **F1.** LOW, consistency. `internal/gateslot/tiers.go:59`, with the same wording at `internal/gateslot/tiers.go:271`.
  - Summary: the `MemoryMB` field doc says "0 leaves it uncapped", and the refusal calls a tier with no `memory_mb` "an uncapped tier".
  - After the diff, such a tier's command runs in a scope whose `MemoryMax` is the verb's own cgroup `memory.max` (`internal/proc/memorycap_linux.go:148-153`). So it is not uncapped, only without a cap of its own.
  - Evidence: `internal/gateslot/tiers.go:59` and `:271` against `internal/proc/memorycap_linux.go:146-156`.
- **F2.** NIT, consistency. `internal/gatecli/tierrun.go:556`.
  - Summary: the doc of `runInvocations` names a refusal only for a tier with memory_mb whose command cannot start under the cap.
  - The diff adds a second refusal at `tierrun.go:676-678`, for a tier without memory_mb whose scope does not start. The doc's closing "a refusal when a command could not be run at all" (`:563`) only partly covers it.
  - Evidence: `internal/gatecli/tierrun.go:556,563` and `:675-679`.

**Tool calls**
1. A grep across the repo for `RunMemoryCappedVia`, `memoryScopeArgs`, nice and `cpu.weight` wording, to find stale references the manifest lacked.
2. A read of the `runInvocations` doc, the gateslot `memory_mb` docs and the `testcover` doc, which describe the changed behaviour and were not in context.
3. A read of the fake starter's argument parsing in `memorycap_linux_test.go` and a grep of `docs/overview.md`, to check whether the new argument order broke the stand-in and whether the overview's `memory_mb` text holds.
4. A read of the `docs/overview.md` gate passage, to check its priority and memory-limit claims against the change.
