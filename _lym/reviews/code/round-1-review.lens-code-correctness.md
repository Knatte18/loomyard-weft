```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. For every function and branch the diff adds or changes, I ran one concrete case through the code step by step.

**Per function or branch: the case I ran, and whether it is correct**

- **`uncommittedOutsideCardWork`, `detachfixer.go:284-297`**
  - before is the zero record because no tree file was read: returns nil. Correct.
  - after.Tree is "" because `treeIdentityAt` failed: returns nil. Correct, and the doc comment says so.
  - before.Dirty=[card.go] and after.Dirty=[card.go fixed.go]: returns [fixed.go]. Correct.
  - before.Dirty=[] and after.Dirty=[]: returns nil. Correct.
  - before.Dirty=[card.go] and after.Dirty=[] (the fixer committed or reverted the card's file): returns nil. The check misses it; see finding 2.
- **`fixAndRerun` tail, `detachfixer.go:259-280`**
  - Re-run abandoned: returns before the reply and the check. Correct, and unchanged.
  - Re-run code 0 with a fixer edit left outside the card's work: the line is appended and the code becomes 1. Correct.
  - Re-run code 2: the code stays 2 through `max`. Correct.
  - The tree file is read before `rewriteTreeIdentity` overwrites it, so before is the front's start identity. Correct.
  - A failed read of the tree file skips the check without a word. Acceptable, and documented.
  - `waitErr` with a successful stop: the fixer is marked dead, then the check runs. Correct, since it catches a half-done edit.
- **`settleLiveFixer`, an earlier run's live fixer, and the abandoned path of `fixAndRerun`**: the fixer's leftover edits get no check. Finding 1.
- **`stopOn`, `skew.go:22-29`**
  - err wraps `*configengine.NewerBuildError` through `fmt.Errorf("weaver: read the gate config: %w")`: `errors.As` matches. It returns `RunResult{}` and "weaver: build skew: batch 01-one stopped: …; way forward: run the step again on the current lym binary…", with no "fix what the stop names". Correct.
  - err comes from `errors.Join(saveErr, stopErr)`: `errors.As` walks the join. Correct.
  - Plain err: same stuck reason as before. Correct.
  - No `st.Stop` is recorded, the same as the earlier stuck path for errors, so there is no new state inconsistency.
  - On a render skew the attempt is left `InFlight` with no strand GUID. The earlier stuck path left it the same way, so this is not a regression.
- **The Run call sites switched to `stopOn`, `run.go:173-859`**: every former `stuck(stopReason(..., err.Error()))` became `stopOn` with the same label. The batch label is "batch 01-one", which matches the test. Correct.
- **`WeaverProducer.Call` skew branch, `weaver.go:83-85`**
  - Skew with a healthy ctx: returns ("", {}, err). Shed's callErr arm persists `callErr.Error()` and returns the same error, so `failedHalt`'s `st.Error == err.Error()` holds. `errors.As` reaches `NewerBuildError` or `NewerBoardCopyError` through the multi-`%w` chain, so `ClassifyHalt(failed, buildSkew=true)` gives `build-skew`. Correct.
  - Skew with a cancelled ctx: `cancelErr` wins, as for any other error. Correct.
- **`TestRunWithFixer` new rows**
  - Without the change, row 1 returns `detachExit{}` where it wants `{Code:1}` and has no stderr line, so it fails as it should. Correct.
  - Row 2 is a negative control. Correct.
- **`TestRun/BuildSkewInABatchIsAnErrorCarryingTheSkew`**: `GateConfig` is first called in `runBatch` (`run.go:419`), so the label names the batch and no strand starts. Correct.
- **`TestWeaverProducer/BuildSkewIsTheCallsError`**: correct.

**Findings**

1. **MEDIUM**, design, `internal/gatecli/detachfixer.go:241-252` and `:169-209`. A fixer phase that ends abandoned skips the new check, and so does a live fixer an earlier run left that a later call settles. Its uncommitted edits stay in the worktree.
   - Abandoned means a passed lease or a signal. Those paths return the abandoned exit, or with `settleLiveFixer` go straight to the gate run, and never call `uncommittedOutsideCardWork`.
   - The next call's front then records the leftover edits in its start identity, `detachfront.go:718-730` and `writeNewRun` at `:862`. That run treats them as the card's uncommitted work.
   - So the fixer edits that #487 is about still reach the card's commit unseen on these exits.
2. **LOW**, design, `internal/gatecli/detachfixer.go:284-297`. The check compares only one direction. A path dirty before the fixer and clean after it is never reported.
   - That covers a fixer that commits card work, for example through `git commit -a` or a directory add that the stencil forbids, and one that reverts a card file.
   - The card's work then lands in a `fix:` commit or is lost, with nothing on stderr.
   - The summary's design note says the check guards a fixer that "ignores the rule", but this breach of the rule passes it.

I made no tool calls and created no throwaway repository.
