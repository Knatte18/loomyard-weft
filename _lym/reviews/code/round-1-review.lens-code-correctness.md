```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens, tracing each changed function and branch with concrete inputs.

**Functions and branches traced**

- `runInvocations`, prebuild then `tierCommandEnv` (`tierrun.go:741-755`). Case: tier with `prebuilt_lym`. `LYM_PREBUILT_LYM` now sits before the tier env instead of after `GOFLAGS`, and each step's env still carries it. Correct.
- `runInvocations`, command without `{test_targets}` (`:765`). Case: a vstest tier. One step with `commandEnv`, as before. Correct.
- `runInvocations`, step loop early return (`:773-784`). Case: the covered step exits 1. It returns exit 1 with the covered command recorded and the covering step never runs, consistent with stopping at the first non-zero exit. Case: a render error. `command == ""`, so nothing is appended and the refusal is returned. Correct.
- `runCommandStep`, TRX dir and refusal paths (`:793-850`). Case: `results: trx` with a render error. The dir is removed. Case: a memory-cap kill. The dir is removed before the refusal. Case: the shell is not started. It returns the refusal with the command. Correct.
- `runCommandStep`, `noTestNotice` (`:846`). Case: a go-json split. `noTestNotice` returns "" for every counter but vstest, and a vstest tier is never split because `test_cache` is go-json only and the counters must match. No false or lost notice. Correct.
- `mustStartTests` (`:271`). Cases: `runsLive`, `NoCarry`, `Manual`, billed tier. Each returns true. This matches `TierEnv`'s own `NoCarry` check. Correct.
- `cachedCoveredTiers` (`:279`). Case: nil `coveredTiers` (guard or vet run). Returns nil. Case: covering tier `NoCarry`. Returns nil. Case: covered tier0 with `test_cache` and a go-json counter. Returns `[0]`, sorted. Its admission is incomplete; see finding 2.
- `splitCachedCovered` (`:303`). Case: empty `cached`. Returns `(nil, testTargets)`. Case: an import path `example.com/m/c`. It goes to rest. Case: unnarrowed `./...` after a listing failure. `ReadDir` of `<dir>/...` fails, `HoldsTierTest` returns true, so `alone` is false and the target goes to rest. Case: `executed` built by `append([]int{n}, Covers...)`. It uses a fresh backing array, so there is no aliasing. Correct.
- `soleCachedTier` (`:330`). Case: package with tier0 and tier1 tests, `cached [0]`, `executed [2,0,1]`. `HoldsTierTest(others=[2,1])` is true, so it goes to rest. Case: a test with no `Require`. It counts for every tier, so it goes to rest. Case: an unreadable dir. It goes to rest. Case: tier0 tests plus tier3 tests. It goes to tier0's share, where tier3 is skipped by `LYM_TEST_TIER=0`, as it was under tier2. Correct.
- `narrowedSteps`, `len(rest) > 0` (`:367`). Case: `./a ./b ./c`. Gives `zero ./b`, then the covering command with `{targets}` whole and `{test_targets}` set to `./a ./c`. Each package runs once. Correct.
- `narrowedSteps`, no shares and no rest (`:369`). Same message and skip as the old code. Correct.
- `narrowedSteps`, all packages covered (`:371`). Case: tier1 run, card scope of one tier0-only package. The covering command is dropped whole, so its `go vet {targets}` no longer runs. See finding 1.
- `numberedTierEnv` for a covered step (`:363`). Case: tier0 with its own `GOFLAGS`. The result is `-skip=^tier0$ -trimpath -p=4` with `LYM_TEST_TIER=0`, the same as a standalone tier0 run. Correct.
- `planTierRuns`, `coveredTiers` (`tiers.go:124-141`). Case: `--no-carry`. The covered tier is not marked `NoCarry`, but `request.runsLive` already includes `noCarry` (`run.go:172`), so `mustStartTests` still returns true. Correct.
- `renderTierCommand` for a covered step with `run.args`. Case: covered command without `{args}`. The args are dropped silently. See finding 2.

**Findings**

1. **BLOCKING, design.** `internal/gatecli/tierrun.go:371-373` (`narrowedSteps` default branch).
   - When every package goes to covered shares, the covering tier's whole command is dropped, `go vet {targets}` included.
   - Hub `gate.yaml`: tier1's command is `go vet {targets} && go test -json {test_targets} {args}` with `covers: [0]`, and tier0 has `test_cache: true`. The keys `batch`, `webster`, `webster-fix`, `darn-write`, `code-burler-fix` and `harden-burler-fix` list tiers `[0, 1]`, so tier1 is the run they keep.
   - Any card, diff or own scope whose packages hold only tier0 tests now gets no `go vet`, where before tier1 vetted them.
   - The stderr line says only that the tier's command does not run; it never mentions vet.
   - Evidence: `tierrun.go:371-373`; hub `gate.yaml` lines 14-26 and 47-62.

2. **MEDIUM, design.** `internal/gatecli/tierrun.go:285` (`cachedCoveredTiers`) with `:808` (`renderTierCommand(step.number, step.tier, …, args)`).
   - A covered tier is admitted without checking that its command holds `{args}`.
   - `renderTierCommand` adds no placeholder the command lacks (`tiers.go:435`, `:459-466`), so for such a tier `run.args` is dropped silently from the covered step.
   - Those args include the caller's words after `--`, the watch `-skip` and the `//lym:only` held-test `-skip` that `planTierRuns` appends (`tiers.go:184-185`).
   - The covered packages then run tests the call filtered out or held back, and the pass is still recorded.
   - `planTierRuns` refuses args only for kept tiers' commands (`tiers.go:151`), never for covered ones.
   - The hub's tier0 holds `{args}`, but the template allows a tier command without it.

Tool calls:
1. Read `internal/gatecli/tiers.go:425-539` (`renderTierCommand`) to see how a covered command without `{args}` renders `run.args`. My context had only its call sites.

No throwaway repositories were created.
