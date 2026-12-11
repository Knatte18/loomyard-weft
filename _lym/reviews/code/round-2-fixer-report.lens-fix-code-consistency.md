```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the new `summary.md` bullet ("Runs waited on from inside a tent are not renewed") agrees with the code and docs around it.

Findings whose set was left unchecked: none (F1's premise is one missing bullet, not a set).

1. **MEDIUM**: `_lym/landing/summary.md`, `## Design decisions`, new bullet, sentence "Such a run gets the detection and the one `[tenter]` notice naming `lym claude login <account>`."
   - **Summary:** The bullet covers every run waited on from inside a tent, but not every such run can send a notice.
   - **Evidence:** `noticeLoginNotRenewed` only logs when `run.runner.notifier == nil` (`internal/shuttleengine/loginrestart.go:105`). `internal/shuttlecli/cli.go:144` builds its runner with `SetPause` and no `SetNotifier`, so a `lym shuttle run` waited on from a tented session's shell gets no notice. Among the non-test constructors, the `SetNotifier` calls found are in `burlercli`, `loomcli/wiring.go`, `webstercli` and `battencli/drive.go`.
   - **Possible change:** Limit the notice claim to runs whose runner has a notifier, such as the loom producer run the bullet already gives as its example.

2. **LOW**: same bullet, same sentence read with the next one ("Its session is restarted only when the account's credentials file already holds an unexpired token...").
   - **Summary:** The notice is stated as unconditional, but it is not sent when the restart happens at once.
   - **Evidence:** `RenewLogin` returns nil for an unexpired token before the `insideTent` check (`loginrenew.go:98-104`). `restartAfterLoginFailure` then restarts without calling `noticeLoginNotRenewed` (`loginrestart.go:77-84`). The notice is sent only when no usable token is there.

Tool calls:
1. Grepped for notifier wiring and for statements about tents in `internal` and `docs`; my context had neither.
2. Grepped the runner constructors and read the loom notifier wiring, to see which waiting runs have a notifier. Its `apierror.go` grep hit no file.
3. Read the `shuttlecli` runner setup and grepped it for `SetNotifier`; the same command read part of `tenter.go`, which gave no finding.

I created no throwaway repository.
