---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tierrun.go#narrowedSteps
    summary: when every package of an invocation goes to covered shares, the covering tier's whole command is dropped, so its go vet {targets} no longer runs; with the hub's tier1 covering tier0, every tiers-[0, 1] key over a narrow scope of tier0-only packages loses vet
    fix: "In narrowedSteps (internal/gatecli/tierrun.go), replace the `default:` case so that when rest is empty and shares is non-empty the invocation is not split: return []commandStep{{number: run.number, tier: run.tier, targets: inv.targets, testTargets: testTargets, env: commandEnv}} and an empty line, so the covering command runs over every kept package as before the change. Keep the `len(rest) > 0` and `len(shares) == 0` cases as they are. Update narrowedSteps' and runInvocations' doc comments to drop the claim that the tier's own command does not run when the covered tiers take every package. In internal/gatecli/doc.go delete the sentence pair 'When every package goes to a covered tier, the tier's own command does not run there and a line on stderr says so; anything else that command runs, such as a `go vet` step, does not run over those packages either.' and state that an invocation whose packages would all go to covered tiers runs unsplit under the tier's own command. In TestRunInvocationsCoveredTierShares (internal/gatecli/testtargets_test.go) change the last row's name to say such an invocation runs unsplit, its wantOutput to \"narrowed ./b -count=1\\nwhole ./b\\n\" and its wantStderr to \"\". In _lym/landing/summary.md update the bullet and the design decision that describe skipping the covering command. Unverified: that the changed row fails once the code is broken back to the skip, which this review did not run."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/testtargets_test.go#TestRunInvocationsCoveredTierShares
    summary: the new test is declared tier0 but spawns a platform shell for every command through runInvocations, against PATTERN-test-speed's tier0 rule of offline and no spawn
    fix: "In TestRunInvocationsCoveredTierShares (internal/gatecli/testtargets_test.go), change `tiergate.Require(t, 0)` to `tiergate.Require(t, 1)`, the lowest tier PATTERN-test-speed allows subprocesses in. Leave the test's own fixture files, which write `tiergate.Require(t, 0)` and `(t, 1)` into the temporary module, unchanged. Change the test-file tier only for this test; the sibling TestRunInvocationsTestTargets lies outside the review range."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/tierrun.go#cachedCoveredTiers
    summary: a covered tier whose command lacks {args} is still admitted, so its share renders without run.args and silently drops the caller's words after --, the watch -skip and the held tests' -skip that the covering command would have applied
    fix: "In cachedCoveredTiers (internal/gatecli/tierrun.go), add `&& strings.Contains(tier.Command, \"{args}\")` to the admission condition beside gateslot.HoldsTargets, and extend its doc comment's second line to say each admitted tier's command also takes {args}, so a share keeps the run's args. In internal/gatecli/doc.go change 'The split needs a covered command that takes targets and the same counter as the tier.' to name {args} too, and update the matching bullet in _lym/landing/summary.md."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/tierrun.go#runTierCommands
    summary: the docs of runTierCommands (Every command gets tierCommandEnv's environment) and tierCommandEnv (the environment each command of run gets) are now false, since a covered share's command gets the covered tier's env
    fix: "In internal/gatecli/tierrun.go, replace runTierCommands' doc line 'Every command gets tierCommandEnv's environment.' with 'The tier's own command gets tierCommandEnv's environment, and a covered tier's share gets env with that tier's own env.' and change tierCommandEnv's opening line from 'returns the environment each command of run gets' to 'returns the environment the tier's own command of run gets'."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/tiers.go:44
    summary: covers is still described as the lower tiers this tier's command runs anyway, here and in template.yaml, while a covered caching tier's packages now run under the covered tier's own command
    fix: "In internal/gateslot/tiers.go:44 change 'Covers lists lower tier numbers this tier's command runs anyway.' to 'Covers lists lower tier numbers whose tests this tier's run executes too.' In internal/gateslot/template.yaml, in the line listing the optional keys, change 'covers (lower tier numbers its command runs anyway)' to 'covers (lower tier numbers whose tests its run executes too)'."
---

### [BLOCKING] A split that takes every package drops the covering tier's go vet

**Location:** `internal/gatecli/tierrun.go#narrowedSteps`

**Issue:** The `default:` case returns only the covered steps, so nothing the covering command runs reaches those packages.
In the hub's `gate.yaml`, tier1's command is `go vet {targets} && go test -json {test_targets} {args}`, it covers tier0, and tier0 sets `test_cache: true`.
The keys `batch`, `webster`, `webster-fix`, `darn-write`, `code-burler-fix` and `harden-burler-fix` list tiers 0 and 1, so tier1 is the run they keep, over a `card`, `diff` or `own` scope.
Any such scope whose packages hold only tier0 tests now runs no `go vet`, where tier1 vetted them before.
The stderr line does not mention vet.
The board entry asks for cache reuse only, so this loss is neither asked for nor licensed.
The code-scope lens raised the same defect as a scope finding, and the handler found it independently.

### [BLOCKING] The new test spawns processes under tier0

**Location:** `internal/gatecli/testtargets_test.go#TestRunInvocationsCoveredTierShares`

**Issue:** The test drives `runInvocations`, which runs every rendered command through the platform shell via `gaterun.RunCommand`.
`PATTERN-test-speed` gives tier0 "nothing: offline, no spawn" and puts subprocesses in tier1, and its entry asks for the lowest tier that fits.
The sibling `TestRunInvocationsTestTargets` has the same fault but lies outside the range.

### [MEDIUM] A covered command without {args} loses the run's args

**Location:** `internal/gatecli/tierrun.go#cachedCoveredTiers`

**Issue:** `renderTierCommand` fills only the placeholders a command holds.
A covered tier whose command lacks `{args}` therefore runs its share without the caller's filter words, the watch skip and the held tests' skip.
Its share then runs tests the call filtered out or held back, and the pass is recorded as if the call's args applied.
`planTierRuns` refuses words after `--` only for kept tiers, so nothing catches this.
The hub's tier0 holds `{args}`, but the template allows a command without it.

### [LOW] Two env docs in tierrun.go now claim every command gets the tier's env

**Location:** `internal/gatecli/tierrun.go#runTierCommands`

**Issue:** `runTierCommands` says every command gets `tierCommandEnv`'s environment, and `tierCommandEnv` says it is the environment each command of run gets.
A covered share's step runs with the covered tier's env from `numberedTierEnv` instead.

### [LOW] The covers docs still say the covering command runs the covered tests

**Location:** `internal/gateslot/tiers.go:44`

**Issue:** The `Covers` field doc and the `covers` text in `internal/gateslot/template.yaml` say the covering tier's command runs the lower tiers anyway.
Under the split, a covered caching tier's packages run under that tier's own command.

## Rejected

- PATTERN-test-speed background, `{test_targets}` holding "the packages holding a test of the tier" (code-affected-set, LOW): the sentence describes the narrowing, which still holds; the split hands the remaining packages to a covered tier's own `{test_targets}`, and no binary without a test starts.
- Missing rows for `cachedCoveredTiers`' admission cases, a test without `tiergate.Require`, import-path targets, the `coveredTiers` wiring in `planTierRuns`, and a failing covered step (code-tests, none raised): each is a single case whose break costs cache hits or reruns, never wrong code landing, so the rubric's test economy raises nothing.
- Config reinterpretation under PATTERN-config-layers: `covers` still means the covering run executes the covered tiers' tests, and `test_cache` still means the tier's results are kept; no existing value needs rewriting to keep its meaning, and F5 corrects the wording.
- Merge danger `two-way` with blast radius `gate`: the diff changes no record or board format, deletes no data and pushes nothing outward, and every effect stays inside a gate run.
- The summary's claim that the covered step sees the same env a covered-tier run sees: a covering tier with `prebuilt_lym` adds `LYM_PREBUILT_LYM`, but tier0 tests cannot use the `lym` binary, so no cached result keyed on it differs.

## Focus verdicts

- `runInvocations` and `tierCommandEnv`: every caller still gets the tier's env on the covering command; the farm path calls `tierCommandEnv` itself; guard and vet runs have nil `coveredTiers`, so one step with `commandEnv`. No command runs under the bare call env.
- `noTestNotice` per step: vstest tiers never split, since `test_cache` needs go-json and the counters must match, so no notice is gained or lost.
- `splitCachedCovered` and `soleCachedTier`: a package goes to a share only when it holds no test of another executed tier and no unrequired test; `{targets}` stays whole for the covering command; a dropped target cannot slip back in. The missing `{args}` check is F3.
- `narrowedSteps`: each package runs once; the all-covered case is F1.
- vstest counters and early return: one step per invocation for vstest, so no double count; every early-return path removes the results directory.
- `planTierRuns`: a covered tier's no-carry comes through `request.runsLive`, which includes `--no-carry`; no other request override applies to a tier declaration.
- Test economy: one table test, literal expectations, no duplicate; its tier is F2.
- Docs: `doc.go` and `template.yaml` match the code except where F1, F3, F4 and F5 say.
