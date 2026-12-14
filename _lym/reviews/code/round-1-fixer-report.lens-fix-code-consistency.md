```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the round-1 fix change set against its surroundings and each finding's set.

Unchecked sets: none. All `endedWalkFloor` callers and `EndedSetFacts{}` constructions carry the new arguments and `Floor`. The other `readEndedSet` callers that pass no floor (`landing.go:190`, `pushclassified.go:836`, `originreconcilemoves.go:625`) lie outside F3's "weft reads" set, and the summary describes them as unbounded.

Findings:

1. **MEDIUM.** `_lym/landing/summary.md`, "What changes", the floor bullet: "A slug the ledger never held, such as a run created locally and not yet pushed, would still page through the whole history. The walk now stops at the floor".
   The fixer left this sentence as it was. Under the F2 change, a slug that the local head's ledger does not hold has no stamp, so `EndedWalkFloor` returns no floor and the walk is unbounded.
   This covers a design file or decision record for a never-held slug, and a run created and then removed locally before a push.
   Only a slug *origin* never held, with a local stamp, is bounded.
   The sentence also disagrees with the fixer's own new Design-decisions bullet, "The walk is bounded only when the local ledger holds a created stamp for every slug asked about".

2. **LOW.** `internal/fabriccore/endedrun.go`, file header (lines 1-2): it lists "which runs the run ledger on origin ends, and whether this machine's own landing of one has reached its Finalize".
   It does not mention the newly added rule, which bounds the walk of the ledger's history (`EndedWalkFloor`).

3. **LOW.** `internal/fabriccore/endedrun_test.go`, file header: it names the ended-set judgments, the next read and the Finalize rows, but not the new `TestEndedWalkFloor` table.

Outside my lens, for the proposal or correctness forks: after an origin squash with a board not yet realigned, `weftEndedCandidates` passes the whole old history to `endedWalkFloor` with no twin. That means one `CommitParents` read per commit and an empty floor, while the summary says the weft's reads set the floor.

Throwaway repositories created: none.

Tool calls:
- One `grep` for `EndedSetFacts{`, `endedWalkFloor(`, "upstream lacks" and "ended-set walk" across `internal`, `docs` and `pattern`: my context had no repository-wide list of these sites.
