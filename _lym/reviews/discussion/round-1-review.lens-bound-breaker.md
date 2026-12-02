```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked each bound, guarantee and claim about existing code in `decision-record.md` and looked for a concrete path that breaks it.

**Claims attacked**
- D1, "Guard keys, so only the hub layer sets them": held. `HubWide` excludes the worktree layer (`internal/configengine/layers.go:129`). The Guard category refuses the local layer (`layers.go:52-65`). Run settings become local-layer documents (`internal/configreg/runsettings.go:37-45`), so a run cannot exempt itself.
- D1, "raising the default never stops the gate" (an entry at or under the default is ignored with a warning): held.
- D2, "a touched package is never cached": broken (F3).
- D2, `(cached)` detection: held. The counter already marks `noBinary` (`internal/gatecli/counters.go:420`).
- D2, carried, reused and `--copies` runs are not checked: held (`internal/gateslot/runlog.go:94-100`, `internal/gatecli/copies.go:41-43`).
- D3, "at most one re-run per tier run, bounded by the tier's timeout": broken (F4).
- D3, "no parent branch, so notices only": held (`internal/gatecli/scope.go:990-991`).
- D3/D4, "judged once; a budget-only result skips the cold fixer and the reruns at every site": broken (F1).
- D4, "exposed the way an unjudged result is": the precedent exists. Unjudged is read from a gate log line (`internal/verifytree/verify.go:570-594`).
- D5, "the `finalize` key runs the whole tree with no test held back": broken (F2).
- D6, "an older `lym` warns on the unknown key and names a reconcile": held (`internal/configengine/config.go:328-365`).
- D6, "the seed in the same turn keeps that window to minutes": broken (F5).

**Findings**

**F1 — MEDIUM — design — D4 (and D3's "judged once")**
A budget-only failure still reaches a whole-verify rerun and a cold fixer at a site D4 does not name, and D4 hands the skip to a function that does neither.
- `verifytree.Verify` runs no fixer and no rerun (`internal/verifytree/verify.go:363-410`). The reruns and fixers live in its callers.
- Weaver's plan-level verify reruns any failure that is neither timed out nor unjudged, and returns `Passed` with `Flaky` when the rerun passes (`internal/weaverengine/verify.go:161-175`).
- Otherwise Weaver builds a failure report for its "verify fixer" (`internal/weaverengine/verify.go:181-190`).
- Webster's end gate also reruns the whole verify (`internal/websterengine/verifygate.go:586-605`). D4 lists that gate among the halting sites but never says its rerun is skipped.
- Counterexample: Weaver's verify measures a touched package at 70 s, and D3's re-run gives 66 s, so the call fails budget-only. Weaver reruns the whole command, which is a second gate call with a fresh D3 cycle. That call measures 59 s, so the result passes as flaky. The budget failure escapes, and D3's measurement is judged twice.
- Fix: name the mechanism. A `verifytree.Result` flag is read from the gate's budget line, as `RunnerCrash` is. Every caller that branches on `Unjudged()` before a rerun or a fixer branches on that flag too, Weaver's plan-level verify included.

**F2 — MEDIUM — design — D5**
The premise that a `finalize` call has "no test held back" is false.
- When the merge-in brought parent commits, Finalize narrows tier0 to the diff with `--tier0-base` (`internal/landingshed/finalize.go:1285-1290`; the `gates` comment in `internal/gateslot/template.yaml`).
- A narrowed gate skips `//lym:watch` tests that no changed file matches (`pattern/PATTERN-test-speed.md:208`).
- Counterexample: an exempt package with watched tier0 tests is measured without them at 55 s. The gate prints a droppable notice, and the orch drops the exemption. The next run that touches the package measures it at 75 s and fails the gate for a package it did not make slower.
- Fix: only an un-narrowed `finalize` call reports an exemption droppable.

**F3 — LOW — design — D2's last sentence (unpinned)**
"A package the run's diff touched is never cached, since its test binary changed" is false for D3's own touched set.
- D3 counts a changed non-Go file in the package directory or its `testdata`. Such a change leaves the binary unchanged.
- On a tier with `test_cache: true`, the package answers from the cache when no test opens that file. It is then unmeasured and never judged.
- The actual pin is the gate's default `-count=1` (`internal/gateslot/pool.go:504`, and the `test_cache` text in `template.yaml`). The record does not cite it.
- Harm is small, since such a package's test time did not change.

**F4 — LOW — design — D3's bound**
"At most one re-run … bounded by the tier's timeout" does not hold when the re-run itself meets an existing rerun path.
- A budget re-run sent to the farm that ends with no verdict falls back to a local run (`internal/gatecli/farmroute.go:155-175`, `rerunAfterFarm`).
- `retryTier` reruns any attempt that hits a shortage, a runner crash or memory pressure (`internal/gatecli/tierrun.go:546-600`).
- D3 orders the existing tier rerun before the budget re-run, but says nothing about rerunning the budget re-run. Worst case is three or four runs per tier run.

**F5 — LOW — design — D6's bound**
"The seed in the same turn keeps that window to minutes" assumes a single rebuild.
- The hub layer is shared across the hub's machines, but each machine rebuilds `lym` on its own.
- Another owner machine still on the older `lym` warns that `gate.package_budget_exempt` is unknown and names `lym config reconcile --layer default --apply` (`internal/configengine/config.go:343`).
- Following that warning removes the seed for every machine.

**Tool calls**
1. Grepped Guard/`HubOnlyWayForward` users, `Prune` callers, and Finalize's narrowing comment. My context lacked whether run settings or a reconcile reach Guard keys, and whether Finalize narrows.
2. Read the `PrepareRunSettings` header in `internal/configreg/runsettings.go`. My context lacked how run settings map onto layers.

I created no throwaway repository.
