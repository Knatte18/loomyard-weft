```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed (F1, F2, F4).

**MEDIUM: F1's "pass `Renames` only at the two amendment call sites" misses a failure that happens after the rewrite**
- **Changed text:**
  - `internal/websterengine/doc.go`: "A failed digest lists only the renames its own attempt's pass applied before the failure."
  - `_lym/landing/summary.md`: "a failure ahead of the rewrite lists none"
  - The new `failBatchInput.Renames` field in `batchfail.go`.
- **Problem:** `auditTerminalFork` (`internal/websterengine/recordbatch.go`, ending around line 842) replaces an already terminal `done` or `stuck` fork record with a failed one. It goes `failOnCorrectness` → `failFromFindings` → `failBatch`, and none of these passes `Renames`.
- **Concrete case:**
  1. A fork reports `status: OK` with the rename A→B.
  2. `record-batch` runs `PostBatchChecks`, which rewrites the later cards to B, and persists a done digest listing A→B.
  3. A second `record-batch` finds an unconsumed fork transcript with a correctness finding.
  4. `failBatch` overwrites `bs.Digest` with a failed digest that has no renames.
  5. The next recovery's `recordedRenames` merges an empty `EarlierRenames` with that empty list, so A→B reaches no later digest.
- **Why it matters:** the attempt's pass did apply the rename before this failure, so the new doc sentence does not hold. The defect F1 describes also stays open on this path. The review's "other failure paths are correct" list leaves this one out.
- **Possible change:** have this path hand the replaced digest's renames to `failBatch`, through `failOnCorrectness` and `failFromFindings`. The other caller of `failOnCorrectness`, around line 474, runs ahead of the pass and should keep passing none.
- **Evidence limit:** established by reading the code, not by running a test.

F2 and F4: no findings.

Tool calls:
1. Read the `recordbatch.go` ranges around `failCardNotDone` and `failFromFindings`, grepped their callers, and read the `webstercli/recordbatch.go` output branch. My context lacked these failure call sites.
2. Read `auditTerminalFork` and the run-exit tail of `recordbatch.go`. My context held only part of that file.
