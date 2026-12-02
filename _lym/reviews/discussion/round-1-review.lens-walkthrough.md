```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked whether the end state meets the decision's purpose.

**Decisions walked**
- **D1, met.** Case: the orch sets `package_budget_exempt` with one entry at 300 s. The template ships an empty list. FillMissing and MissingKeys never descend into a list element (`internal/configengine/config.go:282-290`), so loading accepts the entry. The module is `HubWide` with no worktree layer (`internal/configengine/layers.go:129`), so a run cannot write the key.
- **D2, met.** Case: an uncached `internal/foo` in a tier0 `finalize` run. Tiers run with `-count=1` unless `test_cache` is set (`internal/gateslot/pool.go:504`). The counter already keeps the closing event's `Elapsed` and leaves out `(cached)` packages (`internal/gatecli/counters.go:420-424, 262`).
- **D3, broken.** Case: a task changes `internal/a`, which `internal/b` imports, and `internal/b` runs over 60 s. "The set the gate's `diff` scope computes" includes `internal/b`, so the run that never touched `internal/b` is re-run and fails on it.
- **D4, broken.** Case: a budget-only failure at Webster's end gate. Webster's verify gate reruns the whole verify, which measures again and can pass as flaky.
- **D5, broken.** Case: Finalize's landing verify narrows its `finalize` call with `--diff`. Watched tests of the exempt package are skipped, so the package measures low and is reported droppable.
- **D6, met with a caveat.** Case: the orch reads the newest Finalize records after the rebuild. The caveat is that those records can come from narrowed calls (finding 4).

**Findings**

1. **MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md` D3, the touched-set sentence.
   - D3 defines the touched set as packages whose directory holds a changed file, then equates it with "the set the gate's `diff` scope computes".
   - That scope is the changed packages plus every package whose build or tests reach them (`impactset.DeriveTargets`).
   - Under the computed form, its base can be a green ancestor instead of the merge base.
   - So a run that changes a widely imported package is charged for over-budget dependents it never touched. This misses D3's stated purpose: "charging only the run that changed the package".
   - Evidence: `internal/gatecli/scope.go:322-326` (`derive := impactset.DeriveTargets`, `DeriveChangedTargets` only for own scope or low risk); `internal/gatecli/scope.go:672-676` (green-ancestor base); `internal/gateslot/template.yaml` gates comment (diff scope "and every package whose build or tests reach them").
   - Fix: define the touched set by the changed-file directories alone, from the merge base with the parent. Drop the equation with the `diff` scope.

2. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D4, the verdict-class paragraph.
   - D4 says "`verifytree.Verify` spawns no cold fixer for it and does not rerun it". `Verify` does neither for any result: it runs the command once and parses the log flags.
   - The whole-verify reruns live in its callers, and D4 names only the landing verify's flaky rerun.
   - Walking a budget-only result through Webster's end gate: it is failed, not `TimedOut` and not `Unjudged()`, so the gate reruns the whole verify. That second gate call re-measures under D3, and a pass is logged as flaky.
   - The budget failure escapes, and D3's measurement is re-judged outside D3. D4 lists both as outcomes it exists to prevent.
   - Weaver's plan-level verify has the same rerun.
   - Evidence: `internal/verifytree/verify.go:363-410, 473-482`; `internal/websterengine/verifygate.go:577-590` (rerun after the `Unjudged` check); `internal/weaverengine/verify.go:161-175`.
   - Fix: state the mechanism. `verifytree.Result` gains a budget-only flag read from the gate's line, as `RunnerCrash` is. Every caller that branches on `Unjudged()` before a rerun or a fixer treats budget-only the same way.

3. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D5, the sentence "it runs the whole tree … with no test held back for another key".
   - A `finalize`-key call is not always whole. The landing verify appends `--diff`, or `--tier0-base &lt;base&gt;` (`internal/landingshed/verifygate.go:310-315`).
   - A narrowed gate skips a `//lym:watch` test unless a changed file matches it (`pattern/PATTERN-test-speed.md`, "Narrow tests carry `//lym:watch`").
   - Walk: a cutting task edits only some files of exempt `internal/fabricengine`, and Finalize runs `--diff`. The package's watched tests are skipped, its measured time falls under 60 s, and it is reported droppable.
   - The Finalize-figure premise D5 rests on is false for this case.
   - Fix: report droppable only from a `finalize` call that is neither `--diff` nor `--tier0-base` narrowed. Add that narrowed call to D5's Bound.

4. **LOW, design.** Location: `_lym/discussion/decision-record.md` D6, "every package whose newest Finalize records show it over 60 s".
   - The same narrowing means the newest Finalize record of a package can come from a `--diff` or `--tier0-base` call that skipped watched tests.
   - A ceiling picked from it is too tight, which fails the next run that touches the package.
   - Evidence: `internal/landingshed/verifygate.go:310-315`.
   - Fix: have the orch read each package's time from un-narrowed Finalize records only.

**Tool calls**
- `internal/gatecli/scope.go:207-260` and `grep` for the landing narrowing flags: to see the diff scope's computation and whether Finalize narrows its call. The context lacked both.
- `grep` for `DiffFlag` and `Tier0BaseFlag` callers, and `scope.go:260-330`: to see which callers narrow a finalize call, and the scope's `DeriveTargets` choice. The context lacked both.
- `grep` for `DiffCall` and `Tier0BaseCall` callers, and `scope.go:670-700`: to see which landing site narrows, and the diff base rule. The context lacked both.
- `internal/landingshed/verifygate.go:295-325`: to see when the landing verify adds `--diff` or `--tier0-base`. The context lacked the `gateCall` body.

I created no throwaway repositories.
