```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed.

**1. MEDIUM: an unpushed create-then-remove of a run brings back the unbounded walk**

- **Changed text:** `fabriccore.EndedWalkFloor`, the `created[slug] == ""` check.
- **What happens:** unpushed board commits create run `x` and then remove it. `CommitRuns` claims `x` from both commits (`boardengine/replay.go:167-184`). `localLedgerRuns` takes stamps only from head's ledger (`replay.go`, `addLedgerCreatedStamps(repo, ledger, head, ...)`), so `x` has none and the floor is empty. Origin never held `x`, so it is absent at the tip and in every page. The walk then reads the whole ledger history under the board and push locks.
- **Why it matters:** this is the spin being fixed. The pre-fix HEAD (8ebc1923c) bounded this shape at the local commits' outside parent. The same applies to a design or decision-record path for a slug no ledger holds.
- **Note:** the F2 proposal asked for this check. The case it protects (a pruned run older than the floor) and this one look the same from head's stamps alone. A stamp taken from the local commits' own ledger versions would tell them apart.

**2. LOW: the weft paths can read every board commit's parents**

- **Changed text:** `pull.go` `weftEndedCandidates`, the new `CommitsNotIn` then `endedWalkFloor` calls.
- **What happens:** with a board not yet realigned after a squash, `CommitsNotIn(head, boltTip)` returns the whole old history. `endedWalkFloor` then makes one go-git `CommitParents` read per commit, in `lym fabric pull` and the push retry, under the weft locks.
- **Cost:** these paths did no per-commit board read before. When the old history reaches the root, the floor comes out empty anyway.
- **Wasted reads:** all three callers also read the parents before `EndedWalkFloor` discards them for a stampless slug or a known `start`.

Otherwise I found nothing wrong:

- The changed signatures hold at every caller.
- `readWeftEnded` and `weftEndedByOrigin` both pass the floor.
- With no board commits of its own, `start = head` is sound, because the stamps are read from head's ledger.
- The core rows and the deepened set-aside row each have a failing break shown in the transcript.

Tool calls:

1. `grep` of `CommitsNotIn` and `CommitParents` in `internal/gitrepo`: my context lacked their implementations, so I could not tell the cost of the new weft reads.

I created no throwaway repository.
