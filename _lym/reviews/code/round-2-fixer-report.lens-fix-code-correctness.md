```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (the F1 expired-pointer resend and its test).

no findings

I walked the expired branch with a pointer step: `markStuck` leaves `st.Pending` set, `resentText` sees `PhaseResuming` with no mail and no command, and `sendStep` sends the pointer with the current away line. The reload pointer also runs under `PhaseResuming` (`startReload` enters it), and every other typed step has a command, so it keeps its stored text. If `markStuck` fails, the function returns before anything is resent. The extended test failed with `pending.Text` restored, and the tree is clean after the restore.

Tool calls:
- `grep` for `WithPresence`, `PendingResume`, `stepOutcome` and `resentText`: my context lacked the list of pointer and resend sites.
- `sed -n` spans of `watcher_reload.go`, `watcher.go` and `watcher_compact.go`: my context lacked which phase the reload pointer is sent in and which steps have a command.
