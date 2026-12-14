```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set against its callers, twins, docs and sets.

Sets left unchecked: none. The other sets came out covered: F1's record literals, F4's `runsPageURL` callers, the `HubRun` producers for F6, and both "went on" and "resumed" times for F7.

1. **MEDIUM**, `docs/hub-view.md` actions paragraph and `_lym/landing/summary.md` `run-rows` bullet ("A button whose verb the run's state refuses is disabled"), with `verbRefusals` in `internal/viewcli/runs.go`.
   - The statement is false for `decision`. `decision add` also refuses from the first Code-Review round until Finalize: `scopeClosedRefusal`, `internal/loomcli/decision.go:421-427`; the `add` help says the same.
   - Only a bug's "No test seam" or "No bug fixed" entry passes there.
   - `verbRefusals` sets `DecisionRefusal` only while `Discussion-Write` runs, so on a run halted or running at Code-Review or Weave the `add` button stays enabled and the verb refuses an ordinary entry.
   - Either disable the button for the closed scope, or keep it enabled because of the bug-entry exception and narrow both sentences to say so. The fixer-report should record which.

2. **LOW**, `internal/hubview/actions.go`, the F5 reorder in `checkRunAction`.
   - The twin `checkAction` inbox path still calls `spec.args(item, form)` before `actionDir`.
   - An inbox `goto` posted after the task worktree has gone (stale page) finds `item.Rows` empty and answers "the recipe of X has no row Y" instead of `worktreeAbsentRefusal`. This is the same wrong cause F5 names.
   - The inbox template shows `goto` only with rows, so only a stale page reaches it.

Outside scope, noted only: the hubs panel and header inbox count still link to `/l/now` on a hub with no `Now` layout. That predates this fix.

Tool calls, all for text my context lacked:
- `grep` of callers of `runsPageURL`, `readHubBlock`, `runHalts`, `hasRunsLayout` and `RowsRefusal`: the context had no repo-wide caller list.
- `grep` for `HubRun{` producers and record-name literals: not searched before.
- `grep` of `internal/hubview/doc.go` and of link and disabled claims in `docs/hub-view.md`: the package doc had not been read.
- `grep` of `scopeClosedRefusal` in `decision.go`: its body had not been read.

No throwaway repository was created.
