```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer applied as proposed (F1, F2, F3, F4) and build a counter-case for each.

no findings

- **F1** (`freeLeaderLock` on the `mergeNeedsSession` path and the conflicted-leader path):
  - A leader with no fixer change makes `holdsFixerChange` false, so it frees the lock exactly as before.
  - A leader that `leadsBatch` cleared holds a fixer change, so `keepOutOfBatches` sees the empty outcome and rewrites `failed` at the task head.
  - On the next pass that `failed` entry is `queueAlone` and leads again only after a fresh pre-verify at its new head, which is the intended recovery.
  - A failed outcome write returns its ending with the lock still held. Every other `fail` path in `leadBatch` does the same, so the lock is still released on the way out.
  - The `fz.freeLock()` call moved into a helper, and no remaining caller depends on the old inline form.
- **F2:** the two-sentence comment states what `leadsBatch` now does, and no sibling text still says a fixer-change run never leads.
- **F3:** the new Leader line is consistent with the Batch bullet. It leaves out the empty-outcome-plus-judged-fixer-change case, which is not a state a writer produces (`keepOutOfBatches` always sets `failed` before the fixer runs), so it removes no reachable behaviour.
- **F4:** the sentence says the cause is unknown, which is the finding's own fallback, and it asserts no unverified cause.
- **Tests:** no test pins the restored outcome. A break there costs only extra gate runs and lands nothing wrong, so the rubric counts it as no finding.

No tool calls made. My context already held every changed file. No throwaway repository created.
