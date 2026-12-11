```yaml
lens: fix-code-correctness
outcome: reported
```

No findings from the fix-code-correctness lens.

- **Rename:** an ordinary error returns before the type assertion. On the `*DecisionRecordError` path the result is a real `RenameResult`, and it now carries the render warning. The CLI puts that warning into `ErrFields` only when it is non-empty.
- **Prune:** a dry run returns `noWrite`, so its warning is `""`. An applied prune with nothing to remove still saves and renders, so the `prune --apply` row gets a warning.
- **set-status:** with no released members and no warning, `outputOkWithNoticeAndWarning(map{}, "", "")` writes `{"ok":true}`, as `outputSuccess` did.
- **remove:** the same holds, so the success envelope is unchanged.
- **Web server `setStatus`:** `view, err :=` already declares `err`, so `_, renderWarning, err :=` only declares the new name and compiles. `applyWrite`'s default branch now assigns `warning`, which the later `joinWarnings` calls carry.
- **Callers:** no code outside the changed files calls `SetStatusReleasingProject` or `RemoveTaskReporting`. The `PruneResult{...}` literals found are `fabricengine`'s own type, not this one. `go vet` is clean on `cleanupcli`, `battencli`, `fronttask` and `loomcli`, as it was earlier on `boardengine`, `boardcli` and `boardserve`.
- **New test rows:** the fixer broke `boardCriticalSection` to return `""`. The set-status, remove, rename and prune rows then failed, and the earlier rows kept passing.

No test catches a dropped warning on the web server's release, draft or undraft path. Under the rubric's single-case rule that is not a finding.

Throwaway repositories created: none.

Tool calls:
1. A grep for unkeyed `PruneResult` and `RenameResult` literals and for remaining callers of the changed signatures, plus `go vet` on the dependent packages (`cleanupcli`, `battencli`, `fronttask`, `loomcli`). My context held vet results only for `boardengine`, `boardcli`, `boardserve` and `fronttask`, not for the other packages that call `Prune` and `RemoveTask`.
