```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changed for F3, F4 and F5 (lens fix-code-correctness).

I ran these paths through the changed code and found them correct:
- **`writeLine`, cut fails:** `failed` is set. Later `append`, `retain` and `RollDay` calls are refused. The `rotate` guard returns before any newer day file is created.
- **`rotate`, high-water write fails:** `day` is cleared and the file closed, so the next `append` or `RollDay` reopens the empty file and writes the record. This also holds when the cut failed too, because the guard then refuses.
- **Callers of `rotate`:** `append` and `Store.RollDay` are the only ones, and neither relies on `day` or `file` after an error.
- **F5 format:** the arguments match the verbs and the retention renders as 7. The existing assertions on `id clash` and the sender address still match.

The fix added no tests.

Findings:

1. **LOW**: `internal/creelengine/journal.go`, the new `w.failed` text, "way forward: restart the creel daemon, which cuts a torn last line".
   - **Summary:** the step names no way to restart the daemon.
   - **Evidence:** my grep of `internal/creelcli` and `internal/creelengine` found no stop or restart verb. `doc.go:56` and `server.go:223-234` show the daemon ending on a replaced binary, and `Run` also ends with its context. `doc.go:26` says the next verb starts a daemon that is down. A reader has to know to end the process, for example by the pid in the daemon log.

2. **LOW**: `internal/creelengine/machineinbound.go:78`, "way forward: the sender posts the text anew, which gives it a new sending id".
   - **Summary:** a new sending id can clash again, and the text no longer says when a delivery will succeed.
   - **Evidence:** a clash arises when the sending machine reuses ids. If its ids restarted at a low number while this hub holds several consecutive ids from it, the next post takes the next id, which is also held, and is refused. The removed text said a delivery succeeds once the sender's ids pass the clashing id.

Tool calls:
- grep for readers of `writer.day`/`writer.file`, `rotate` and `RollDay` callers, and restart verbs: my context did not show all callers or the CLI verbs.
- grep of `server.go` and `doc.go` for how the daemon exits and starts: my context held neither passage.
