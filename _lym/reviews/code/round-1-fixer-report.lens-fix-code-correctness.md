```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed (lens fix-code-correctness).

**MEDIUM: `RepairRemovedStrandLinks` (`internal/shuttleengine/accountlinks.go`) skips opened sessions when any run directory is unreadable**
- It calls `repairOpenedLinks` only when `findRunByStrand` returns `ErrNoRunRecord`.
- `findRunByStrand` (`rundir.go`) returns a plain error instead when the strand matches no run and any run directory has a corrupt or missing `run.json`. That includes a concurrent start that has not written its record yet.
- Concrete case: an opened tented session retargets `plugins`, and its pane runs `lym reed remove` while one such directory exists under the run root. The function logs a Warn and returns, so the link is never put back or noticed.
- `StopStrand` tries the opened record on any `FindRun` error, so the two removal paths disagree.
- The new opened-removal test row uses an empty run root, so it passes with this defect in place.

**MEDIUM: comment in `cmd/lym/main.go` above `orchcli.InstallLinkNotifier()` states behaviour the code does not have**
- It says the notice arrives "as creel mail from TENTER, whichever runner repaired it".
- `noticeLink` prefers `r.notifier`, so loom, burler and webster runners send under their own programs. TENTER signs only for runners with no notifier and for `RepairRemovedStrandLinks`.

**LOW: the revival link check (`reviveLine`, `tenter.go`) fails open on the same condition**
- For an opened session's strand, `strandSessionOwner` returns `worktreeRoot` when any run record is unreadable.
- The new `sessionOwner != worktreeRoot` guard then skips `checkGuardedLinks`, so the session revives inside tenter over a retargeted link.

**LOW: the F1 repair in `relaunchForReprompt` (`relaunch.go`) has no test**
- F1 named this path as broken, and the only new relaunch row drives `relaunchUnderAccount`.
- Removing `runner.repairGuardedLinks(run.state)` from `relaunch.go` would leave the new tests green, by reading the tests; I did not run this.

No other broken caller or wrong result found. No throwaway repository was created.

Tool calls:
- One Bash call: grep for `EnableTraverseRunHooks` (my context did not show whether root's pre-run, and so the notifier install, runs for `reed` verbs; it does) and a read of `findRunByStrand` in `rundir.go` (my context showed only its first lines).
