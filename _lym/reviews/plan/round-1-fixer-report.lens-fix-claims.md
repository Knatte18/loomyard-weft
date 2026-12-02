```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims this fix added or rewrote hold against the code at HEAD (lens fix-claims).

I checked every new sentence that asserts a bound, a behaviour or a fact about the code. Two claims are wrong.

**[BLOCKING] Card 7: the new `TestFinalize_IndexRowOverRealParents` row runs no gate.**
- Changed text: card 7, the row "the operator's hand squash of the task into the parent, then a Finalize pass whose merge-in gate (`recordingGate`) fails…". It says that giving the run's queue entry `landingqueue.OutcomeFailed` keeps it from leading, so the pass goes through `mergeAndGate` and then the resume goes through `landUnderLock`. It also says a held parent skips the gate only on the batch-leading path. That last premise came from the reviewer's fix.
- What is wrong: once a queue entry exists, `actOnOutcome` reads whether the parent holds the work before it looks at the outcome.
  - `internal/landingshed/finalize_queue.go:104-110` has `held, err := fz.parentHoldsWork()` and then `if held { return queueHeld, nil }`, which comes before `case landingqueue.OutcomeFailed: return queueAlone`.
  - `internal/landingshed/finalize.go:578-583` sends `queueHeld` to `fz.landHeld`, before any `mergeAndGate`.
  - The held read is `fabricengine.ParentHoldsTaskWork` (`internal/loomcli/landingdeps.go:170-175`), which ends in `pair.HoldsWork(parentRef, taskHead)` (`internal/fabricengine/replay.go:267`). That is a check on the work the parent holds, and a hand squash of the unchanged task head passes it.
- Result: with the squash done first, the pass that enqueues `OutcomeFailed` goes to `landHeld` without running a gate, so the row cannot halt on a gate as written. The claims "held parent skips the gate only on the leads path" and "the resume lands through `landUnderLock`" are both false.
- A route that works is the reviewer's other alternative: after the squash, give the task branch a new commit (a fixer change). `HoldsWork(parent, taskHead)` then fails, and the pass reaches `mergeAndGate`.

**[MEDIUM] Card 6: the new bound on `FindLanding` does not hold.**
- Changed text: card 6, "read with `f.code.Log(parentTip, gitrepo.LogQuery{FirstParent: true})` (newest first) and cut at base … So the cost follows the commits the parent gained since the task forked, never the parent's age."
- First problem: `Log` has no way to stop at a given commit.
  - `LogQuery` offers only `FirstParent`, `Since`, `PathPrefix`, `Limit` and `MessageFilter` (`internal/gitrepo/historyreads.go:118-137`).
  - The walk ends early only on `Limit` (`historyreads.go:154-175`).
  - So the history read still walks the parent's whole first-parent history in-process. Only the `IsAncestor` spawns (`internal/gitrepo/ancestry.go:21`) are bounded, so "never the parent's age" is false for the read.
- Second problem: the text assumes base lies on the parent's first-parent chain. A merge base reached only through a merge's second parent is never met, so "cut at base" never cuts and the bounded list is undefined. The card states no rule for that case.

I created no throwaway repositories.

Tool calls I made, each for code my context did not show:
1. `finalize*.go` queue-action grep and `finalize.go:690-740`, to see the landing path after `mergeAndGate`.
2. `finalize_queue.go:85-130` and `finalize.go:570-600`, to see how `actOnOutcome` picks an action and routes `queueHeld`.
3. `finalize.go:600-624` and `parentHoldsWork`, to see the held land check.
4. The `ParentHoldsTaskWork` wiring in loomcli, plus `IsAncestor` in `ancestry.go`.
5. `fabricengine.ParentHoldsTaskWork` in `replay.go`.
6. The return of `parentHoldsTaskWorkAt` (`replay.go:267`), to see whether a squash counts as holding the work.
