```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker review: I tried to break each bound, guarantee and claim about existing code that the decision record states. Two findings are BLOCKING, four MEDIUM and two LOW.

**Findings**

1. **BLOCKING — D5: a narrowed call can still report an exemption droppable.** D5 assumes a key whose scope is `all` measures the whole package, and its bound says only a narrowed run never reports. Two inputs break that:
   - `internal/gatecli/only.go` (`withOnlyTests`) holds back the `//lym:only` tests of every key the marker does not name, even under an `all`-scope key. If an exempt package keeps its slow tests under `//lym:only finalize`, a `webster` call measures it under 60 s and reports it droppable.
   - An `all`-scope key that lists only lower tiers measures fewer tests than the Finalize figure D6 seeds the ceiling from. For example, a tier0-only `all` call on a package that is also cut by covers measures only its tier0 tests, comes in under 60 s and reports droppable. The orch then drops the exemption, and the next Finalize on tier2, with covers, fails touched runs.
   - Fix: base "droppable" on a call that ran every tier the ceiling was measured on, with no tests held back. Alternatively, report it only from the Finalize key.

2. **BLOCKING — D4: a budget failure still reaches cold fixers.** D4 promises a budget-only failure never reaches a cold gate fixer, but the acceptance criteria cover only the card fixer (`internal/gatecli/cardfixer.go`).
   - The row gates (Finalize, darn-write, code-burler-fix, webster-fix) go through `verifytree.Verify` and `gatefixer`. `internal/verifytree/verify.go` withholds a fixer only from an `Unjudged` result, meaning a runner crash or a memory stop (lines 106–127).
   - A budget failure is an ordinary failed exit code, so it is "judged", and verifytree hands it to a cold fixer. That fixer could delete tests to make the gate green, which is the outcome D4 exists to prevent.
   - Fix: make the "budget only" verdict visible to verifytree/gatefixer, for example as a new non-fixable class, and add that row path to the acceptance criteria.

3. **MEDIUM — D3's cost bound.** "At most one extra test run of each over-budget package per tier run" breaks in two ways:
   - D3 re-runs every over-budget package, including untouched ones that cannot fail. Suppose a shared `internal/testkit` change slows ten untouched packages past 60 s: every Finalize then re-runs all ten for nothing but notices. Re-run only touched packages that are over their budget.
   - verifytree reruns a failed command once, and commit `dea070600` has Finalize rerun failed gate tests before spawning a fixer. A budget failure that names no failed test can trigger a whole second gate call, which repeats D3's re-run. The record states neither interaction.

4. **MEDIUM — D1: raising the default can stop every gate.** Load refuses an exemption at or under the default. If the orch later raises `package_budget_sec` above an existing exemption (say 60 → 120 while `internal/loomcli: 90` stands), the gate config stops loading. Every gate call on the hub then refuses until both keys are edited together.
   - Fix: a warning, or treat such an entry as stale (D5's notice), rather than a load refusal.

5. **MEDIUM — D2/D5: a cached package can look droppable.** D2 says a cached package "carries no measurement", but today the counter does not tell cached results apart (`elapsed_seconds` ≈ 0, plus a "(cached)" output line).
   - A tier with `test_cache: true` that reaches a cached exempt package under an `all` key reads about 0 s, which is under the default, so D5 reports it droppable.
   - D5 and its acceptance criteria must exclude cached packages, and D2 should say the counter has to detect "(cached)". `finalize-tier2-no-cache` will make Finalize itself cached.

6. **MEDIUM — D6: the seed can be lost before the check goes live.** The claim that an older `lym` warns and goes on holds for loading: the hub layer is `LayerDefault`, and `internal/configengine/config.go` `warnUnknownKeys` only warns. But that warning's own way forward is `lym config reconcile --layer default --apply`, which removes the unknown keys.
   - If anyone, including hubreconcile, follows that warning between the seed and the rebuild, the seed disappears silently and touched runs on `internal/fabricengine` fail once the check goes live.
   - The record also does not say how the orch writes a key the old template lacks. Whether `lym config gate --set` accepts it is unverified.

7. **LOW — D3: re-runs make gate calls longer.** They can push a call past the overrun budget of the `chase-idle-gate-overrun` dobby chase, so a slow but working gate gets chased. Not stated.

8. **LOW — D3: the re-run may measure a different selection.** For a card or diff-scope call, the first measurement may be narrowed while the re-run covers the whole package. Taking the lower figure still works, but "re-run once by itself" should say the re-run keeps the call's test selection.

**Claims that held**

- D1's Guard classification: the run cannot loosen it, since the gate module is hub-wide and a task session cannot write it.
- D2: counter elapsed is test-binary time, and a failed package is skipped.
- D2: a narrowed run over budget implies the whole run is over (setting load aside).
- D3: a call with no parent touches nothing.
- D3: the farm fallback path is reached as with any tier run.
- D3: the untouched shared-testkit slowdown is stated in its bound.
- D6: an unknown key only warns on load.
- Open risks: the fabric tasks running under their ceiling is already stated.

**Tool calls**

1. `internal/configengine/config.go` lines 315–345, plus the doc grep: needed whether the hub (default) layer warns or refuses an unknown key, which my context had only as a one-line grep.
2. Grep of configengine/configcli for refusing keys the template lacks: needed for how the orch's D6 write behaves under an older binary.
3. Grep for `//lym:only` sites and verifytree rerun/fixer lines: needed whether `all` scope holds tests back, and how verifytree decides on reruns and fixers.
4. `internal/verifytree/verify.go` fixer and unjudged lines, plus `internal/gatecli/only.go`: needed to confirm a budget failure would reach a gatefixer, and how `//lym:only` narrows a key.
