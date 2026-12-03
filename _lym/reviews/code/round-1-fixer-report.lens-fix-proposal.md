```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the as-proposed fixes (F1 variant, F11, F12, F13, F9 and the like) with concrete cases.

**Findings**

1. **MEDIUM** — F11, `accountswitch.go` `SwitchAccount`, `writeLaunchedAccount` moved after `updateAccountFile`.
   - The reorder only flips the failure case. When the `account.json` write fails after the row update, the row names the new account and `account.json` still names the limited one. The function returns `(false, err)` and `recordPick` is skipped.
   - The caller treats the switch as not done and the session keeps running on the limited account, but the row now says it moved.
   - The run record is what a resume reads, and the row is what the account view shows. The next limit also excludes the wrong account (`launched.Account` versus `row`).
   - Evidence: the new order in `SwitchAccount` is `updateAccountFile`, then `writeLaunchedAccount` (which can fail), then `recordPick`. Neither failure order is atomic. A sounder fix writes the run record first and rolls it back to `launched` when the row update fails.

2. **MEDIUM** — F1, `RunDir` persisted in `pullrequest.Record` and `samplerengine.Record`.
   - `pullrequest.Record` is documented as reaching another machine with the pair's push, and the sampler record is a tracked file. A `RunDir` written on one machine is an absolute path that does not exist on the other.
   - With `spec.ResumeRunDir` set to that path, `resumeConfigDir` finds no `account.json`. It then falls through to `resolveLaunchAccount` and `writeLaunchedAccount(runDir, fresh)`, which writes under a foreign path. That write may fail on a missing parent or on permissions, which would halt the row's resume.
   - Run directories are also removed (`rundir.go:434` `os.RemoveAll` in `sweepOrphans`; `run.go:729`, `735` and `756` remove them on failed starts). A resume after removal re-picks, which is the original F1 defect (the resume can land on an account without the transcript).
   - Not verified: whether `state.WriteJSON` creates missing parent directories. My grep did not show a `MkdirAll` in its first lines.

3. **LOW** — F9, `docs/overview.md`, "the first other unblocked, logged-in account of the forecast order".
   - The `SwitchAccount` code comment says "pickAccount ... exclude", so it excludes the launched account and applies `loggedIn` and the blocked check. The text is accurate.
   - It omits that candidates are limited to the hub's letters, and that a run with no recorded account excludes the row's account instead. This is only a minor imprecision.

4. **LOW** — F13, `clearStaleAccountWaits`.
   - The early returns in `startReady` (`catchUpOwed`, `MaxRuns == 0`, `holdReadyBeam`) skip the clear. A task whose recorded wait is followed by a ready-beam hold still shows "waits on account room".
   - The review's own examples (max_runs, plan-ahead, backoff, task limit, hub cap) are covered, so this is residual.
   - Also, `current.Starts` is read before the loop, and `admitStart` writes inside it. The `asked` guard prevents clearing those, so this is fine.

5. **LOW** — F12, `resolveLaunchAccount`.
   - On an `accountLaunch` failure the function now returns `"", ...`. That is consistent with the other error returns. No defect found.

**Tool calls**
1. One `grep` for `WriteJSON` and `MkdirAll` in `internal/state`, plus the run-dir removal sites in `shuttleengine`. My context lacked `state.WriteJSON` and the sweep code.

No throwaway repositories were created.
