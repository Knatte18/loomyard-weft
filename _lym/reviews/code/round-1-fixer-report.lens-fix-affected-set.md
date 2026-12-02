No findings.

Task: lens fix-affected-set. Re-ran the search for F2's set, the sites that reload `run.state` from disk without folding the held ended waits, and checked F3's set, the writers.

- F2: only `Run.Stop` and `updateRelaunchRecord` replace `run.state` with a disk reload inside `updateRunState`; the fix folds the held waits at both. The other `loadRunState` callers read other runs' records, not the handle's. `accountrelaunch.go:92` copies only `RelaunchingAt`; `run.go:1107` (`typePendingPrompt`) sets only `PromptOffset` on `run.state`; `relaunch.go:84` restores a saved copy.
- F3: only `Stop` and `updateRelaunchRecord` empty the held list. The field doc does not name `Stop`; rated no finding.
- F1 and F4: single-site findings, no set to rerun.

`wait.go:522` reads the held waits for the deadline count, and `endOrAppend` is idempotent over a copy that already holds the wait; no change needed.

Throwaway repositories created: none.

Tool calls:
1. grep for `run.state =`, `updateRunState(run.runDir`, `unrecordedUsageWaits` and `foldUnrecordedUsageWaits` in non-test files: every site that reloads, folds or reads the held waits.
2. grep for `loadRunState` and `.state = ` outside `stop.go`: other disk reloads of the handle's copy.
3. Read of `run.go` 1095–1134: `typePendingPrompt` for a reload of `run.state`.
4. Read of `accountrelaunch.go` 80–119: `settleStaleRelaunch` for a whole-record reload of `run.state`.
