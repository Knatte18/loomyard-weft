```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set.

1. **LOW**
   - **Changed text:** `internal/landingshed/doc.go`, the rewritten `--tier0-base` sentences ("tier0 then runs over the packages the run's whole change and the parent commits merged by that merge reach"). Also the rewritten `gateAndFix` doc lines and its Info log in `internal/landingshed/finalize.go`.
   - **Problem:** F3's fix recorded the darn exception in `pattern/PATTERN-gate-slot.md` and the change description, but not in these twins. They still say tier0 is narrowed whenever the merge brought parent commits and the key has scope `all`.
   - **Evidence:** the PATTERN now says "A darn Finalize's tree-scoped call keeps its targets, which the flag does not narrow". `computeScope`'s targets branch returns `scopeTargets` and prints "so --tier0-base narrows nothing". For that same call, `gateAndFix` still logs "the gate runs tier0 over the diff from the task's merge base ... and its other tiers whole", which the F3 finding named as describing a narrowing that did not happen. The F3 `fix` key did not ask for these sites.

2. **LOW**
   - **Changed text:** `_lym/landing/summary.md`, the new Bounds bullet "tier0 narrows this way only when the merge-in under the lock brings commits".
   - **Problem:** the untouched headline and intro still read as covering any moved parent ("narrows tier0 in the other case too, when the merge-in does bring parent commits"). The new bullet does not say what the gate runs when the lock-free merge-in brought the commits: the locked merge-in is up to date, so the gate runs its call whole, or with `--diff` if another verify passed that tree. A reader of "tier0 still runs whole at every `adopt` gate, and at a Finalize with an unmoved parent and no other verify's pass of the tree" can take "unmoved parent" to exclude this case, where the parent did move.
   - **Evidence:** `Finalize.Call` runs `mergeUnlocked` before `landUnderLock` → `mergeAndGate`, and the second `mergeParent` overwrites `mergedUpToDate` and `mergeInBase`.

Outside my lens, for the parent: by that same code path, the feature narrows only when the parent moves between the lock-free merge and the locked one. This looks much narrower than the title "when the parent moved" suggests, and is worth stating in the fixer-report.

Tool calls: none.
