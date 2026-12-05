```yaml
lens: fix-affected-set
outcome: reported
```

Task: check the sets under the review's findings (fix-affected-set lens).

**Finding: LOW — `internal/orchcli/doc.go:48-49`, package doc of the in-pane hand-off**
- **Summary:** the doc says the detached move "checks and relaunches once it exits". The fix added a case it does not mention: a move whose starter still runs after the 30s wait leaves the orch unmoved and logs why.
- **Evidence:** `moveaccount.go` now has the `afterPID > 0 && proc.IsAlive(afterPID)` guard. The `StartAccountMove` doc, the `Long` help and the change description all state it. `doc.go:48-49` and `doc.go:56-58` are the only prose that doesn't. The `Long` help covers the case; this package doc is the file a reader opens to understand the hand-off.
- **Why only LOW:** it leaves a sibling stale, and nothing behaves wrongly.

**Finding: LOW — `internal/claudecli/doc.go:15-16`, claim that the relaunch outlives the calling session**
- **Summary:** it still says "The relaunch outlives the calling session, which is the orch itself when the orch runs the verb." The fix makes the relaunch wait for the calling session to exit, and it is skipped when the session outlives the wait.
- **Evidence:** `placeaccount.go:57` calls `StartAccountMove(location, os.Getpid())`, so the caller is the `afterPID` the new guard checks. The claim matches the summary text the fix corrected.
- **Why only LOW:** this call path hits the guard only if the calling session runs past the wait, so the sentence reads as a stale cross-reference.

**Checked, no gap:**
- **F1:** `StartAccountMove` has one caller (`placeaccount.go:57`). `awaitExit` has one use, in `moveAccountCmd`.
- **F2:** `IsAncestor` has two definitions, `proc_linux.go:316` and `proc_windows.go:132`, with no darwin or other-OS file. `proc.IsAncestor` has one consumer, `orchcli/cli.go:299`. The `doc.go` line is updated.
- **F4:** the account-check doc sites are `docs/reference/claude-accounts.md`, which the fix updated, and `internal/orchcli/doc.go`, which already states the hand-off. `README.md` and `loomcli/doc.go` hold no account-check text.

**Not checked:**
- F3 (a coverage-gap finding, not a set).
- F5: its set is one symbol, and I did not re-read it.

No throwaway repositories created.

Tool calls (2, of 6 allowed):
1. A grep across `internal`, `docs` and `cmd` for `awaitExit`, `StartAccountMove` and `outlives`, plus `IsAncestor` definitions and the account-check doc sites. My context lacked the callers and docs outside the edited files.
2. A grep of `orchcli/doc.go`, `README.md`, `loomcli/doc.go` and the `IsAncestor` consumers in orchcli. My context lacked `orchcli/doc.go`, which the fix did not edit.
