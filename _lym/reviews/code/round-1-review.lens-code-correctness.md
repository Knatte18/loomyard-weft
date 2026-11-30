```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I walked each function and branch the diff adds or changes with one concrete input each.

**Functions and branches checked**

1. **`gateslot.DiffCall`** (`internal/gateslot/tiers.go:526`):
   - Case: `"lym gate test --wait --gate finalize"` → `"... --gate finalize --diff"`. Correct.
   - Case: the darn tree-scoped call with targets, `"... --gate finalize ./a/..."`, gives `"... ./a/... --diff"`. Cobra parses it, `withGateScope` returns early on the targets, and `--diff` is silently a no-op. Correct, since targets replace the scope.
   - Case: an empty command never reaches it, because `gateCall` returns `ok=false` first. Correct.
2. **`verifyGate.gateCall` with `overDiff`** (`verifygate.go:282`):
   - Case: `overDiff` with a landing key whose gate.yaml scope is `diff` (`card` and `marked` behave the same). The rendered `--diff` call is refused by `gateKeyRefusal` (`run.go:102`) with a non-zero exit. **Not correct**, see F1.
3. **`verifyGate.passedByAnotherCall`** (`verifygate.go:188`):
   - Case: nil `command` or nil `treePasses` → false. Correct.
   - Case: `command` returns an error → logs a warning, returns false. Correct; the later `gateCall` surfaces the same error.
   - Case: `treePasses` fails on a `HeadTree` error → logs, returns false, so the gate runs whole. Correct.
   - Case: passes = [own, `own --diff`] → false. Correct.
   - Case: passes = [`FailedTestsCall` of the darn-write key], which a Darn-Write arrival can record on tree T as its only pass of T → true. That narrows the landing on a tree only a few named tests passed. See F3.
   - Case: own = the tree-scoped call, passes = [the whole `finalize` call from a pass whose tree-scope answer differed] → true, and the gate is narrowed. Acceptable.
4. **`gateAndFix` narrowing** (`finalize.go:1307`):
   - Case: `mergedUpToDate` true, darn-write pass on HEAD's tree → `--diff`. Correct.
   - Case: the unlocked merge brought commits, the locked merge is up to date, and the merged tree has no pass → whole. Correct.
   - Case: return from the fixer → the passes re-merge, `mergedUpToDate` is recomputed, and the fixer's tree has only the own key's whole pass → whole. Correct.
   - Case: retry after `ErrMergeInRequired` → `mergeParent` runs again and resets the flag. Correct.
   - Case: a resumed process → `mergedUpToDate` starts false and is set by `mergeUnlocked`'s merge before the lock. Correct.
   - Case: a flaky rerun inside `check` keeps the `--diff` command and renders the failed tests alone. Correct.
5. **`mergeParent` setting `mergedUpToDate`** (`finalize.go:1583`):
   - Case: `Resolve` errors or comes back Stuck → returns before the assignment, so the flag keeps the previous merge's value. The call then ends, so nothing reads the stale value. Correct.
   - Case: `failAsCulprit` sets the flag but never gates through it. Correct.
6. **`newVerifyGate` `treePasses` and the batch gate**: `newBatchGate` copies `treePasses` but never sets `overDiff`. Correct.
7. **`verifytree.PassesOnTree`**:
   - Case: an empty, missing or old-format record → nil. Correct.
   - Case: two entries on the tree → both commands, in record order. Correct.
8. **`gatecli` `withGateScope` under `--diff`**: a key of scope `all` gets `all=false`, then the computed form; the Finalize key takes the merge base with no green ancestor. Correct.
9. **`flagShapeRefusal` `--diff` without `--gate`**: refused. Correct.
10. **`gateKeyRefusal` `--diff` with a key of another scope**: refused in-process. A detached call bypasses this, see F2.
11. **`testRequest.words()` with `--diff`** (`detachfront.go:344`): `diff` is never emitted. **Not correct**, see F2.

**Findings**

- **F1 — MEDIUM, design, `internal/landingshed/finalize.go:1308` (and `verifygate.go:282`)**
  - Summary: Finalize appends `--diff` whatever the scope of the landing key, so an up-to-date landing whose key is not scope `all` fails its gate and spawns a fixer.
  - The narrowing never checks the key's scope. `gateKeyRefusal` refuses `--diff` beside a key of scope `diff`, `card` or `marked` (`internal/gatecli/run.go:102`), so the verify fails with a non-zero exit.
  - `recordFailure` then writes the landing failure record, the rerun is skipped because the log has no test runs, and `runFixer` spawns a fixer over a refusal no code change mends.
  - It is reachable: nothing in gateslot forces the `finalize` key to scope `all`, and the gatecli doc's "a Finalize row whose `gate_key` names another key" admits other keys.
  - Fix: narrow only when the key's scope is `all`, for example by reading it through the told `tiers`/config lookup, or have `gatecli` treat `--diff` beside a key of scope `diff` as a no-op.
- **F2 — MEDIUM, design, `internal/gatecli/detachfront.go:344`**
  - Summary: `testRequest.words()` leaves out `--diff`, so a capped agent call loses the flag.
  - The detached runner rebuilds the call from `call.words` (`detachfront.go:274`, `907`). A non-`--wait` agent call of `lym gate test --gate finalize --diff` therefore runs the key whole.
  - It hashes to the same key directory as the plain call, so it joins a whole run. A `--diff` beside a key of scope `diff` also escapes its refusal, because `cappedCall` checks only `flagShapeRefusal`.
  - The landing's own `--wait` call is unaffected.
  - Fix: emit `--diff` in `words()` when `r.diff` is set.
- **F3 — LOW, design, `internal/landingshed/verifygate.go:202`**
  - Summary: any command other than the key's own call counts as "another call's pass".
  - That includes a `gateslot.FailedTestsCall` pass, which covers only the named failed tests and which both Darn-Write's first-runs-failed-tests arrival and the landing flaky rerun record through `Verify`.
  - The claim "verify gates already passed on the same tree" can therefore rest on a pass of a few tests.
  - Today the finalize `--diff` call recomputes its own impact set, so nothing is under-run beyond the documented bound. The predicate still states more than it checks.
  - Fix: count only passes whose command is a gate-key call with no `--` args, or document that any recorded pass counts.

Tool calls:
- grep in `internal/gatecli` for `detachRequest`/`Args` and the refusal call sites, to confirm the detached runner rebuilds from `words()` and which refusals the capped front runs; my context lacked the runner's parse path.
