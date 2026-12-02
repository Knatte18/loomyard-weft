```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: for each finding fixed as proposed, I tried to build a case where the reviewer's change itself is wrong.

**[MEDIUM] Card 6's FindLanding bound (F6) fails when base is off the parent's first-parent chain**
- **Changed text:** `_lym/plan/06-find-landing.md`, the FindLanding bullet: "the list is the first-parent commits from parentTip down to base, base included … cut at base", and "So the cost follows the commits the parent gained since the task forked, never the parent's age."
- **Case:** take a `--no-ff` landing, such as the card's own hand-merge row or a parent-side merge made without squash. The parent's tip H has keptTip as its second parent.
  - base = `MergeBase(keptTip, H)` is keptTip itself, and keptTip is not on the first-parent chain.
  - "Cut at base" never matches, so the list runs to the root.
  - The ancestry walk, oldest first, then runs one `IsAncestor` spawn per commit of the parent's whole history before it reaches H. That is the unbounded cost F6 set out to remove, on the commonest path.
  - The same happens whenever base reached the parent through a second parent, and the squash fallback then walks the whole history too.
- **Evidence:**
  - `Repo.Log` (`internal/gitrepo/historyreads.go:154`) takes a tip and a `LogQuery` with no stop-at-commit field.
  - The card's earlier fallback rule, "one that base does not reach", was a bound that holds off the chain.
- **Change that holds:** end the list at the first first-parent commit that base reaches (an ancestor of base), inclusive. A commit that is an ancestor of base and has keptTip as an ancestor equals keptTip, so nothing below it can qualify, and the bound holds whether or not base sits on the chain.
- **Also wrong:** "never the parent's age" does not hold even then. `Log` without a `Limit` still walks the whole first-parent history in-process through go-git. Only the git spawns are bounded.

**Cases I built that held up:**
- **F1:** the child branch in `TestMain` plus the tier1 re-exec of `os.Args[0]` is sound.
  - The spawn-observability guard scans production files only.
  - Self-re-exec tier1 tests already exist, for example `internal/verifyrun/run_tied_integration_test.go`.
- **F3:** the order of the rewritten row is reachable.
  - With `OutcomeFailed`, `actOnOutcome` answers `queueAlone` (`finalize_queue.go:112-113`), so the run never leads and goes through `mergeAndGate`.
  - On the resume the kept tip stays, because the task tip equals the earlier `MergeCommit`.
  - The squash fallback then finds the squash after base.
  - Not verified: how `ownerChecks`, `landCheck` and `syncParent` treat `held=true` on that pass. I had no tool calls left for it.
- **F2, F5, F7–F10:** no case found where the proposal is wrong.

Throwaway repositories created: none.

Tool calls:
1. `finalize_queue.go:110-135`, the `finalize.go` held-parent call sites, and `HoldsWork`: to check whether the failed outcome keeps the run out of the leads path, and what HoldsWork costs. My context lacked both.
2. `finalize.go:440-456` and `568-624`: the other `parentHoldsWork` paths that could reach `landHeld` before the gate.
3. The head of `cmd/lym/spawnobservability_test.go`, and a search for tests that re-exec `os.Args[0]`: to see whether a tier1 test using `exec.Command` breaks a guard.
