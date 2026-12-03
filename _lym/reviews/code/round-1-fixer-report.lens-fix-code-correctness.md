```yaml
lens: fix-code-correctness
outcome: reported
```

Lens: fix-code-correctness. I ran each changed branch of `judgeAskCopies`, `snapshotAskRecord` and `sameAskBesidesReportDirectory` by hand, and found nothing wrong.

no findings

Walk-through results:
- **`judgeAskCopies`, spawn id:** `Changes` already requires the `TrailerCommit` and `FileAt` seams that `ReadRecords` needs. `lymWrittenRecords` has already called `ReadRecords` by then, so a `ReadRecords` error here adds no new failure path. An empty `SpawnID` returns nothing, so the record stays named.
- **`judgeAskCopies`, number check:** the precedence is right. A renumbered earlier ask and two asks sharing a number both return nil before any report path is collected. The Number-1 collision row would have exempted the Code-Review report copy without it; the red-check showed that row fail.
- **`judgeAskCopies`, undecodable copy:** an undecodable record copy returns nil, nil, so `checkoutChanges` names the path with the restore way forward. The same holds for an undecodable snapshot copy, through `decoded=false`. The lock-acquisition error from `ReadParentAskCopy` is swallowed the same way, which fails safe because the path is then named.
- **`snapshotAskRecord`:** a found copy is used as it is. With no copy and an empty head it returns the empty record. With no copy and a head it reads `FileAt` with the anchor-relative path, as `FileAt` expects. A not-found answer gives the empty record, and a bad JSON answer gives `decoded=false`. A `FileAt` error propagates as an operational error.
- **`sameAskBesidesReportDirectory`:** two empty reports both become "." and compare equal. An empty report against a set one differs, which still counts as a change.
- **Callers:** `Changes` is the only caller of the changed signature. The `verify_test.go` fixture's `FileAt` shim fixes the 17 `TestDriftVerify` failures; its fixture heads are `records-*`, which the commit store does not hold, and the shim answers those as not found.
- **Added test rows:**
  - Every new row failed under its own break: prefix seed, disabled number check, error return, report normalization removed, copy disabled, fallback disabled.
  - `SnapshotWithoutAnAskCopyReadsTheRecordAtItsHead` builds its base before removing the copy, and its `FileAt` stub keys on `rev` and the anchor-relative path.
  - The fixture `scope.json` sits on the code root and in no `Changed` or `Untracked` list. `Committed` is false there, so `lymWrittenRecords` is unaffected.

One observation, not a finding: with no snapshot copy, a `FileAt` error on an unreachable head, such as a rewritten records history, now halts with a bare error. The existing `ReplacedDecisionRecord` read has the same shape, and I found no evidence this path is reachable.

Tool calls: none; my context already held every changed file, the review and the rubric.
Throwaway repositories created: none.
