```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (fix-proposal lens, over F2, F3, F4, F7, F8).

**1. MEDIUM: F2, "Nothing is then stopped for a restart that would be refused"**
- **Changed text:** `internal/shuttleengine/tentingrestart.go`, the docs of `TentingChanged` and `tenterAcceptsRestart`; the restart paragraph in `doc.go`; `_lym/landing/summary.md`, "probes every guarded path before it stops anything".
- **Summary:** the recorded paths belong to the account of the latest launch, but the restart can launch under a different account.
- **Case:** a session starts on account A. The worktree's account then resolves to B while the session keeps running, for example after a switch another session caused. The tenting switch turns on. The pre-stop check probes A's recorded paths and passes. `relaunchUnderAccount`, documented as launching "under the account the worktree now resolves to", stops the process, and `prepareLaunch` probes B's paths. If the policy lets the session write B's settings or credentials but not A's, `endFailedRelaunch` ends the run as died.
- **Evidence:** `accountrelaunch.go`, the `relaunchUnderAccount` doc and its `stopForRelaunch` → `prepareLaunch` order. Claude's `accountGuardedPaths(launched.ConfigDir)` is per account directory.
- **Resolution:** either probe the account the restart would resolve to, or state this exception in those texts.

**2. LOW: F4, the temporary `chmod` is not safe against concurrent checks**
- **Changed text:** the `probeScript` `chmod u+w` / `chmod u-w` branch in `internal/tenting/tenting.go`.
- **Summary:** two launches probing the same owned, mode-closed path can leave one of them reporting nothing.
- **Case:** checks A and B both fail the first `writes` and both read `??-` from `ls`. A runs `chmod u+w`, B runs `chmod u+w`, A tests and runs `chmod u-w`, then B's `writes` fails. B passes a path the session can open with `chmod`. Another interleaving gives the same result: B's `ls` runs while A has the mode open, so B skips the branch after its first `writes` already failed.
- **Evidence:** the script takes no lock. The nonce comment in the same script says concurrent checks are expected.

No findings on F3, F7 or F8.

Tool calls: none.
