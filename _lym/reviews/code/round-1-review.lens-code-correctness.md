```yaml
lens: code-correctness
outcome: reported
```

Task: review the correctness of the code the diff changes (lens code-correctness).

**List: function or branch, case run, result**

`DiscardDetachedChanges` (`internal/fabricengine/detach.go:102`)
- `headRef` fails: wrapped error, nothing changed. Correct.
- HEAD on a branch with an uncommitted edit: refused, and the edit is kept. Correct.
- `Status` fails: wrapped error, no reset. Correct.
- No tracked change, or only an untracked file: `nil, nil`, no reset. Correct.
- One modified file plus one untracked file: reset to HEAD, returns the modified path, the untracked file stays. Correct.
- Staged changes: `reset --hard` clears the index and the tree. Correct.
- The gate moves the detached HEAD: resets to the new HEAD. The checkout back to the branch still works. Correct.
- `CurrentSHA` or the reset fails, such as on a left `index.lock`: wrapped error, tree still dirty. Correct.
- Path request: the container is the parent of the target, ownership is any warp worktree, and the N/A reason is non-empty. The gate passes. Correct.
- A dirty submodule: `reset --hard` does not clean inside it, but its path is returned as put back. The result is wrong: see finding 2.

`Detach.Discard` wiring (`internal/loomcli/landingdeps.go`)
- `Open` fails: the error is returned. Correct.

The `gate.verify` wrapper (`internal/landingshed/finalize_batch.go:669`)
- `fz.gate.verify` nil: `newBatchGate` has already set a real verify, so there is no nil call. Correct.
- Pass, failure, probe, config-refused retry and failed-test rerun: all go through `runMarked` to the wrapped verify, so each is discarded before the next. Correct.
- Verify passes, discard fails: the joined error ends the call through `fail`. If the tree is still dirty, the deferred restore replaces that ending with a halt naming the paths. Correct.
- Verify cancelled by a joining run: the discard takes no context, so it still runs. `gateWatched` sees the error and counts the stop. Correct.
- Verify passes, discard fails and a run joined: `gateWatched` reads the error as the stop, so the discard error is not reported. A dirty tree still halts in the deferred restore, and a clean one is gated again. No wrong landing. Correct.
- A pause stops the command inside `Verify` after it rewrote a tracked file: wrong. See finding 1.

`discardGateChanges` (`internal/landingshed/finalize_batch.go:711`)
- Empty list: no log line. Correct.
- Error: wrapped with `%w`. Correct.

`landingParentTarget`, `parentLedgerKey`, `errNoParentPair`
- Moved with bodies unchanged. Correct.

**Findings**

1. **MEDIUM, design, `internal/landingshed/finalize_batch.go:670`**
   Summary: a batch gate stopped by a hub pause and rerun after the resume meets its own rewritten files, and a run is blamed for them.
   - The wrapper discards only after `Verify` returns, but `Verify` reruns the command inside itself.
   - When a pause passes its grace end, `runAndRecord` returns `stopped`. `Verify` waits for the resume and loops back to `DirtyPaths` (`internal/verifytree/verify.go:464-471`, `495-502`).
   - Files the stopped command rewrote are still there, so it returns `StatusDirty` without running the gate. Only then does the wrapper discard them.
   - `verdict` turns `StatusDirty` into a non-empty reason (`verifygate.go`, case `StatusDirty`). `judgeBatchGate` matches neither unjudged nor budget-only, so it returns `batchGateBlames` (`internal/landingshed/finalize_batchgate.go:33-43`).
   - `bisectBatch` then runs. With two commits it gates only the first. If that passes, the second run gets the outcome `failed`, though no test failed on its work.
   - This is reachable: the landing gate has a pause hold (`internal/loomcli/landingdeps.go:321`), and a hub-wide pause still counts for a run holding the parent lock (`internal/verifytree/hold.go:31`).
   - The blame path for a dirty result existed before the diff. The diff's claim that each gate run's changes are discarded does not hold here.
   - Fix: also discard before the rerun inside `Verify`, for example through a hook on the site that runs after a pause stop. Or have the wrapper call verify again after the discard when the result is `StatusDirty`.
   - I traced this through the code and did not run it.

2. **NIT, consistency, `internal/fabricengine/detach.go:98-101,132-136`**
   Summary: the returned paths are those that were dirty before the reset, so a submodule with changes inside it is reported as put back when it is not.
   - `Status` passes no submodule option (`internal/gitrepo/statusreads.go:63-67`), and `ResetHard` runs plain `reset --hard` (`internal/gitrepo/reset.go:21`).
   - The landing still halts safely in the restore, since `checkoutClean` names the path (`internal/fabricengine/destroy.go:1131-1138`). Only the log line and the doc comment are wrong.
   - This rests on git's documented behaviour. I did not run it.

**Tool calls**
1. `judgeBatchGate`, `gateUntilJudged`, the rest of `runAndRecord` and `runUnderHold`, and the `VerifyHold` wiring: my context had their call sites but not their bodies.
2. `NewPauseHold` and `holdsParentLock`: needed to tell whether a pause can stop a gate that holds the parent lock.

I created no throwaway repository.
