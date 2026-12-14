```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (F1, F2, F3, F5, F6).

**1. MEDIUM: F2, the stamp condition in `fabriccore.EndedWalkFloor` (`internal/fabriccore/endedrun.go`)**

One stampless slug removes the floor for every slug, even when the tip decides the stampless one and it needs no history.

- **Case:** the board holds two unpushed commits. One prunes `old`, which origin's tip still holds. The other adds `new`.
- `old` is not in head's ledger, so it has no stamp and the floor is empty.
- `old` is decided at the tip. `new` is stamped and absent at the tip, so it pages the whole ledger history under the board lock and push lock.
- Before this fix, `new` was bounded at the local commits' parent. This is the spin the change set out to remove.
- **Possible repair:** apply the stamp condition only to slugs that `TipRuns` does not hold, for example where the core first asks for history.

**2. MEDIUM: F2, the same condition and the rewritten design decision in `_lym/landing/summary.md`**

A run that origin never held also loses its bound if a later local commit removes or renames it before any push.

- **Case:** one local commit adds `x` and the next removes it, both unpushed.
- `CommitRuns` claims `x` (`boardengine/replay.go`, the `!kept` loop).
- `localLedgerRuns` stamps only from head's ledger, so `x` has no stamp. It is absent at the tip, so the walk covers the whole history.
- This is the never-held case the bound exists for. The summary names only the "pruned run whose design file a local commit writes" example.
- **Possible repair:** take the stamp for such a slug from the local commit's own ledger version. Otherwise, state the gap.

**3. MEDIUM: F3, `weftEndedCandidates` calling `endedWalkFloor` over `CommitsNotIn(head, boltTip)` (`pull.go`)**

After origin's board history is squashed, and before this board is realigned, `local` is the board's whole old history.

- The weft paths have no realign twin, so `endedWalkFloor` runs one go-git `CommitParents` per commit, under the weft locks.
- That is a per-commit in-process decode over tens of thousands of commits, the cost class this change removes. These paths did not do it before.
- The push-after-rejection path avoids it through `facts.Local` and `TwinCommit`.
- I inferred this from the code and did not measure it.

**F1, F5 and F6:** I built no breaking case. One note on F5: `endedLedger` gives no `Created`, so since F2 the deepened row always runs with an empty floor. A wrong floor on the weft path, such as swapped `CommitsNotIn` arguments, would not fail it.

**Tool calls**
1. `grep` of `boardengine/replay.go` for `Runs` and `entriesBySlug`: my context showed `CommitRuns`, but not which entries `Runs` returns. It returns all of them, so a stamp is missing only when head lacks the entry or the entry has no `Created`.

I created no throwaway repositories.
