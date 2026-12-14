```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes on a concrete input.

**Per function or branch: the case I ran, and whether it is correct**

- **`EndedSetNext`, every slug decided at the tip** (`fabriccore/endedrun.go:118-127`): absent is empty, the loop breaks at once and it returns done. This matches the old early return. Correct.
- **`EndedSetNext`, one page judged, history not ended, slug still absent:** it asks `FieldEndedHistory`. Correct.
- **`EndedSetNext`, empty last page with no floor** (`HistoryEnded`, `History` and `HistoryRuns` both empty): it returns done with the slug absent. Correct.
- **`EndedSetNext`, a slug found partway through a page:** the remaining runs are skipped and it returns done. Correct.
- **`readEndedStep`, first history read** (`History` empty, `HistoryRuns` empty): it goes to the page read. A page read but not yet judged takes the default branch and reads `History[len(HistoryRuns)]`. Correct.
- **`readEndedHistoryPage`, first page, 64 path commits, no floor:** `--max-count=64` returns 64, the overlap is 0 and `HistoryEnded` is false. Correct.
- **`readEndedHistoryPage`, second page when exactly 64 commits exist:** it starts at `History[63]` with limit 65. git lists only that commit, the drop leaves an empty page, so 0 < 64 sets `HistoryEnded`. Correct, with nothing repeated or lost.
- **`readEndedHistoryPage`, second page with 64 or more commits left:** 65 come back, the drop leaves 64, and the history goes on. Correct.
- **`readEndedHistoryPage`, can `page[overlap:]` panic on an empty page?** No. The start commit was listed by an earlier walk over the same tip, path and `^floor`, so git lists it again. Correct.
- **`readEndedHistoryPage`, floor set and history ends:** the floor is appended once, and `^floor` keeps git from also listing it. Correct.
- **`readEndedHistoryPage`, floor equal to the tip** (realign replay where origin's tip is the twin): `tip ^tip` is empty, so `History` is just the floor, whose runs equal the tip's runs. The slug stays absent and the read is done. Correct.
- **`readEndedHistoryPage`, git fails:** the error is returned with `facts` unchanged, and the Bolt pull stores it in `EndedErr`. Correct.
- **`endedWalkFloor`, twin set:** returns the twin. The twin is on the chain of `originTip` (= `Upstream` = the resolved `Tip`) and has `LastHeld`'s tree, so its ledger is the ledger the local commits start from. Correct.
- **`endedWalkFloor`, linear local commits L1←L2 on origin commit P:** the floor is P. Any non-local parent of a commit not reachable from upstream is reachable from upstream, so the floor is always an ancestor of the tip. Correct.
- **`endedWalkFloor`, a local merge whose second line starts from another origin commit:** only first parents count. If both lines have a non-local first parent, it returns "" and the walk is unbounded. Correct, and safe.
- **`endedWalkFloor`, a local root commit or a head sharing no history:** parents are "" or local, so the floor is "" and the walk is unbounded, as the doc states. Correct.
- **`endedWalkFloor`, `firstParent` fails:** the error propagates and the callers wrap it. Correct.
- **`endedWalkFloor`, floor reachable from the tip but off its first-parent chain:** git stops where the first-parent chain meets the floor's history. The floor's ledger is judged last, but the ledger history between the fork point and the floor is never read. This only matters for a non-linear board, which the summary says does not occur. I raise no finding.
- **`GatherRealignFacts` twin index:** `IndexFunc` over the root-first chain gives the oldest twin, and `TwinCommit` is set only when `Twin` is. Correct.
- **`readEndedCandidates` against `realignOrReplayBoltOntoUpstream`:** both take the local commits and the twin from the same `RealignFacts`, judged under the locks. The pull's replay action carries `Base` from the same facts. Correct.
- **`FirstParentPathCommits`, invalid floor:** returns `ErrInvalidSHA`. Limit 0 adds no `--max-count`. Correct.
- **Floor premise, run pruned before the floor and then touched by a local commit:** wrong result, see F1.

**Findings**

**F1. MEDIUM, design. A run pruned before the floor and then touched by a local commit is no longer set aside.**
- **Location:** `internal/fabricengine/replay.go` `endedWalkFloor` (lines 218-242), with `readEndedHistoryPage` lines 212-214.
- **Summary:** For a slug the floor's ledger does not hold, the floor is not a bound on where the slug can appear.
- **Evidence:** `boardengine.FabricReplay.CommitRuns` (`internal/boardengine/replay.go:157-165`) claims a slug from any design-file or decision-record path, whether or not `board.json` holds that slug. `localLedgerRuns` (`fabricengine/replay.go:500-503`) stamps only slugs the head's ledger holds. `CreatedStampMatches` (`fabriccore/endedrun.go`) matches every run when the stamp is empty.
- **How it goes wrong:** a run X is ended and pruned on origin before the floor. A local commit on top of the floor then writes X's design file or decision record. X now has no created stamp, so any old entry would match it. The old full walk found X in older ledger history and judged it done or removed, so the commit was set aside. The new walk stops at the floor, X stays undecided, and it is read as not ended. The replay then sends the pruned run's files back to origin.
- **Against the record:** the record bounds the walk only where it passes the history any slug of the local commits can appear in, and asks for the pre-lock split if no such bound holds. For this shape the bound does not hold.
- **Against the summary:** its premise, that a run the local ledger holds with a created stamp cannot match, covers stamped slugs only, not stampless ones.
- **Fix options:** bound only slugs the floor's ledger holds, and walk the full history for the rest. Or give that case the pre-lock split the record names, or a ruling from the parent.

**Tool calls**
1. `bolt.go:462-475` and a grep for `CommitRuns` implementations: my context lacked how `readEndedCandidates` resolves the tip and which ledger implements `CommitRuns`.
2. `internal/boardengine/replay.go:130-200`: my context lacked the real ledger's `CommitRuns`, which decides whether a local commit can claim a slug its ledger lacks.

I created no throwaway repository.
