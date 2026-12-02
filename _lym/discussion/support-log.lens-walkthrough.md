```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's stated purpose.

**Findings**

1. **BLOCKING, D5 and D2: a tier run that measures only part of a package wrongly reports an exemption as droppable.**
   - Case: `internal/fabricengine` is exempt at 160 s, seeded from Finalize's covering tier2 run. A `webster` gate (scope `all`) runs tier0 on its own, and fabricengine's tier0 tests take 25 s.
   - Step: D5 compares the 25 s against the 60 s default and prints "exemption can go". `lym gate report` lists it, and the orch drops it.
   - End state: the next Finalize fails every run that touches fabricengine. That defeats D5's purpose and D6's seed.
   - Evidence: D2 measures per tier run ("holds every tier the run's call covers"), while D1's exemption is per package with no tier. So a tier call that covers fewer tiers measures less of the package. D5's bound excludes narrowed calls only, not lower-tier calls.
   - Fix: report a droppable exemption only from a call whose tiers cover every tier of the gate that seeded it. Alternatively, key exemptions by tier.

2. **BLOCKING, D2 and D5: a cached package reads as 0 s, not as "no measurement".**
   - Case: tier0 has `test_cache: true`. An `all`-scope call gets a cache hit for exempt fabricengine.
   - Step: per exploration item 3, the counter does not filter cached packages, and it records `elapsed_seconds` of about 0.
   - End state: D5 sees 0 s, which is under the default, and reports the exemption droppable. `finalize-tier2-no-cache` will bring cache hits to Finalize too.
   - Evidence: D2 states "a package the Go test cache answered carries no measurement" as if the counter already behaves that way. No decision tells the counter to detect the `(cached)` output and mark the package unmeasured.
   - Fix: the record must require that detection.

3. **BLOCKING, D4: a budget-only failure at a Go-site gate has no defined end state.**
   - Case: Finalize's `finalize` gate (tier2 covering 0 and 1) fails on a touched package that measured 75 s twice.
   - Step 1: D4 says the failure "goes back to the agent that called the gate". At Finalize, and at Parent-Align, Webster's end gate and the darn row verify gates, the caller is Go (`internal/landingshed/verifygate.go`, `internal/loomshed/verifygate.go`), not an agent.
   - Step 2: before D4 is consulted, landingshed's flaky rerun runs. Its rule is "a failure whose report lists tier and guard runs alone". The budget finding names no Go test, so the rerun runs the whole verify again, adding a full tier2 call.
   - Step 3: if that rerun's package time falls under the budget, landingshed calls the result a flaky pass. That re-judges D3's lower-of-two outside D3.
   - End state: the record says neither whether the run halts and with what way forward, nor whether the landing rerun is skipped for budget findings.
   - Fix: name the Go-site outcome, which is a halt naming the package and the way forward to cut its tests, and exclude budget findings from landingshed's flaky rerun.

4. **MEDIUM, D1 and D6: the exemption map's keys contain dots.**
   - Case: the orch seeds `github.com/Knatte18/loomyard/internal/fabricengine: 160` in the hub layer.
   - Step: `KeyName` and the `--set` path spell `<module>.<dotted path>` (`internal/configengine/config.go` near line 104), so an import path's dots split into path segments. A user-keyed mapping must also be declared in the Spec's `OpenMaps`, or every entry warns as an unknown key (`internal/configengine/doc.go` near line 91).
   - End state: D6's write and D4/D5's key-name messages are mis-rendered or warn.
   - Fix: D1 should declare the map an open map and say how an entry is written, for example a whole-map flow mapping, and how messages name an entry.

5. **MEDIUM, D3: the re-run's test selection is unstated.**
   - Case: a card gate has narrowed the package by `//lym:watch` skips or a filter, and the package measures 70 s.
   - Step: D3 re-runs "the same tier's command, with its targets narrowed". The `{targets}` placeholders change, but nothing says the filter, `{args}` or watch skips carry over. A re-run of the whole package measures a different set of tests.
   - End state: the lower-of-two comparison mixes two different test sets. Usually that is harmless, because the narrowed set is lower, but the comparison D3 relies on is not the same measurement twice.
   - Fix: the re-run keeps the first run's selection.

6. **LOW, D3: a change under `testdata/` does not count as touching the package.**
   - Case: a run grows a package's fixture under `internal/x/testdata/`, which slows `internal/x`'s tests.
   - Step: "a file in the package's directory" is ambiguous about subdirectories that are not packages. The `diff` scope maps files to packages, and `testdata/` may not map to `internal/x`.
   - End state: a run that adds time pays nothing. That misses D3's purpose ("the run that adds tests pay").
   - Fix: count a change under the package's non-package subdirectories as touching it.

7. **LOW, D6: the trigger "before the hub's `lym` is rebuilt" may be unenforceable.**
   - Case: landing batches rebuild and re-gate (`finalize_batch.go:102`), and later runs gate with whatever `lym` the hub runs.
   - Step: the record names no point at which the check goes live, and nothing stops a rebuild before the orch seeds.
   - End state: if the rebuild comes first, runs that touch fabricengine fail until the seed lands. This is a bounded window, and D6's own rationale names that failure.
   - Fix: state the window, or ship the template default and seed in the same orch turn as the landing notice.

**Walkthrough list**

| Decision | Case used | Purpose met? |
|---|---|---|
| D1 | orch seeds fabricengine's import path | Partly; key spelling and open-map gap (finding 4) |
| D2 | covering tier2 measures fabricengine, tier0 with cache hit | Met for tier2; cached and lower-tier cases misread (findings 1, 2) |
| D3 | touched gatecli measures 75 s, re-run 58 s, so it passes with a notice | Met; selection unstated (finding 5) and `testdata/` gap (finding 6) |
| D4 | card gate failure reaches the Webster agent: met. Finalize failure | Card gate met; Finalize has no end state and the landing rerun interferes (finding 3) |
| D5 | webster tier0-only call on exempt fabricengine | Not met; false droppable notice (findings 1, 2) |
| D6 | orch seeds after landing | Met only if the seed precedes go-live (finding 7) |

**Tool calls**

- `git show --stat dea070600` and a grep for rerun sites: my context lacked how Finalize routes a gate failure (rerun, then fixer).
- A grep of `internal/landingshed/verifygate.go` and `internal/loomshed/verifygate.go` for fixer and rerun: my context lacked the Go-site gate failure path that D4 must cover.
- A grep of `internal/landingshed` for rebuild and of `internal/configengine` for dotted paths and open maps: my context lacked when `lym` rebuilds, and how config map keys are named and declared.
