```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F1, F3, F6, F7, F8, F9, F11, F10, F2, F5) and report breakages.

**Findings**

1. **MEDIUM**: `connection.endRun` with `!emptied` (`internal/farmserve/connection.go`, changed `over := ... || !emptied`).
   - Summary: a failed empty now deletes the lease from `c.runs` while the caller still believes it holds the lease, so the follow-up run hangs instead of being refused.
   - Evidence:
     - `runSession.run` calls `release(false)` before `sendRunEnd`, so the caller still gets the run's result with `ok` true. The result's `Run` call leaves the lease "held for a follow-up Run" (`farmLease` doc, `farmattempt.go`).
     - The caller then sends a follow-up `FrameRunStart`. `startRun` returns silently when `run == nil` (`connection.go:376-379`), and no refusal or `RunEnd` is sent.
     - The data frames go to a mux receiver that `endRun` already unregistered.
     - The caller's `lease.Run` waits for a `RunEnd` that never comes. Its deadline starts only after `sendTree` returns, so the wait is bounded only by `allowance` (tier timeout plus 2× grace plus setup).
     - This path is the budget re-run (F9), which then ends as "the farm sent no result within …".
   - Breakage: a rare failure (the directory removal failing) turns into a minutes-long stall. Answering a `RunStart` for an unknown lease with an empty `RunEnd`, or telling the caller the lease is gone, would close it.

2. **LOW**: `WorktreeChanges` executable-bit comparison (`internal/gitrepo/treepack.go`, `(entry.mode == executableMode) != (info.Mode()&0o111 != 0)`).
   - Summary: on a worktree with `core.fileMode=false` (a `/mnt/c` or FAT mount under WSL, where every file reads as 0755), every 100644 tree file is listed as changed.
   - Evidence: the old `git diff` honoured `core.fileMode`, and the raw comparison does not. The farm still gets correct files, but the delta becomes the whole tree as a tar and the base-tree saving is lost.
   - The reviewer's `fix` text asked for this comparison, so this is a cost of the proposal, not a slip in carrying it out.

3. **LOW**: `treeStore.discardBroken` (`internal/farmserve/treestore.go`).
   - Summary: any `TakePack` failure wipes the hub's whole store when no other checkout is running, including a failure caused by one bad or truncated pack from the caller.
   - Evidence: `repo.TakePack` errors are indistinguishable from store corruption. The store's up to 16 held trees are discarded, so the hub's next runs each send a full pack again. The rest of the logic holds: `active` is counted under `mu`, and `open` takes `mu`, so a checkout that starts after the removal re-inits cleanly.

I found no breakage in F8, F9, F11, F2, F3, F5 or F10. I traced these cases:
- F9: `followUpLease` leaves `Trees` and `MissingModules` consistent, and `sentBase` is set only on a finished attempt, which is the only path to `rerunOnFarm`.
- F11: `[::1]:80` is not stripped, so it is still refused as naming a port, and a stripped `[fd7a::1]` fails `SplitHostPort` as intended.
- F8: resetting `delta` to the zero `treeDelta` clears `BaseTree`, `PackBytes` and `Removed`.

Throwaway repositories created: none.
Tool calls made: 0. My context already held every changed file.
