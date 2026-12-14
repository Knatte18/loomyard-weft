```yaml
lens: code-scope
outcome: reported
```

My task: the code-scope lens, mapping each change in the diff to the board entry's Goal fix points and the record's `Added after Discussion` entry.

**Decisions**
- G1: read the ledger file's history with git's own path walk, not go-git.
- G2: read it newest first and stop as soon as every slug asked about is decided.
- G3: do not hold the board lock and the push lock across that read. The parent's added entry drops this point.
- A1 (added entry, parent, 2026-12-14): the read stays under the locks and must stay bounded. A slug the ledger never held must not walk the whole first-parent history. The walk stops past the history the local Bolt commits' slugs can appear in, and an undecided slug reads as not ended. If no such bound holds, do the pre-lock split.

**Per change**
- C1, `internal/gitrepo/firstparentreads.go` `FirstParentPathCommits` gains a limit and a floor: traces to G1, G2 and A1.
- C2, `replay.go` `readEndedStep`/`readEndedHistoryPage` replace `repo.Log` with git's path walk, paged by `endedHistoryPageSize`: traces to G1 and G2.
- C3, `fabriccore/endedrun.go` `HistoryRead` becomes `HistoryEnded`, and `EndedSetNext` asks for page after page: traces to G2.
- C4, `EndedSetFacts.Floor`, `endedWalkFloor`, the floor appended last in `readEndedHistoryPage`, the floor set in `readEndedCandidates`/`endedByOrigin`: traces to A1.
- C5, `RealignFacts.TwinCommit` in `GatherRealignFacts`, passed through `bolt.go` and `boltrealign.go`: traces to A1, the floor for the squash realign.
- C6, the callers that pass `""`/`0` (`pull.go`, `landing.go`, `pushclassified.go` ×2, `originreconcilemoves.go`, `committedfile.go`): forced by the signature changes in C1 and C4.
- C7, the test changes (`endedrun_test.go`, `boltrealign_test.go`, `firstparentreads_integration_test.go`): forced by C1, C3 and C5.
- No change traces to no decision.

**Per decision**
- G1: built by C1 and C2.
- G2: built by C2 and C3.
- G3: dropped by A1, so no change is due. The diff keeps the read under the locks, which matches A1.
- A1: partly built by C4 and C5. Two parts are not built:
  - the "else do the pre-lock split" branch, when no floor holds;
  - any bound on the weft-pull ended read inside `lym fabric pull`.

**Findings**

1. MEDIUM, scope. `internal/fabricengine/replay.go` `endedWalkFloor` (lines 218–242 in the diff piece).
   - When the local commits have no first parent outside them, or more than one, `endedWalkFloor` returns `""` and the walk stays unbounded under the board lock and the push lock.
   - A1 requires a bound under the locks, "if no such bound holds, do the pre-lock split after all". The diff does neither for these shapes.
   - Evidence: the doc comment at replay.go:222 ("with none, or with more than one, it is empty and the walk is unbounded"). The summary's Design decisions also say such local commits "get no floor and keep the unbounded paged walk".

2. MEDIUM, scope. `internal/fabricengine/pull.go:670` `weftEndedByOrigin`, and the weft pull's ended walk at pull.go:313–316.
   - Inside `lym fabric pull`, the task's own verb, the weft pull reads the ended set under the weft's push lock and write lock, taken by `lockWeftForReplay` at pull.go:640–658.
   - It passes an empty floor.
   - A slug the Bolt ledger never held still walks the ledger file's whole first-parent history. An example is a run whose board entry was created locally and not yet pushed, while its weft commits are ahead.
   - A1 asks that such a slug never walk the whole history. Goal bullet 2 wants the walk to stop, and such a slug is never decided, so it never stops.
   - Evidence: pull.go:670 `readEndedSet(..., candidates.created, "")`; the summary's line "The weft pull, the landing check and the origin reconcile pass none and keep the paged walk unbounded."

**Tool calls**
1. `sed`/`grep` of `internal/fabricengine/pull.go` (lines 280–330 and 640–720, plus the lock helper). My context lacked which locks the weft pull's ended read runs under and how it reaches `readEndedSet`.

I created no throwaway repository.
