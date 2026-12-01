```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 and F2 proposals as carried out (fix-proposal lens).

**LOW**: `internal/farmserve/apt_integration_linux_test.go`, `TestAptGetContract`, the `aptCause(got) != aptCause(recorded)` comparison. The proposed exact-line comparison depends on the host's locale, so the test can fail on a correct host.
- `cmd.Env` is `aptEnv(os.Environ())` plus `APT_CONFIG`, and `aptEnv` only appends `DEBIAN_FRONTEND`, so the session's `LANG`, `LC_ALL` and `LANGUAGE` reach `apt-get`.
- The recording's line is the English `E: Unable to locate package lym-no-such-package`. A host with apt's translations installed and a non-English locale would print a translated message after `E: ` and fail the test.
- The older update comparison does not depend on the message text on success (exit code and `namesHeldLock` false).
- The record, as `verdict.yaml` quotes it, asks only for the exit code and "the package it names".
- A sound change is to set `LC_ALL=C` on the contract run's environment.
- I did not run it under another locale, so the translated output is inferred, not observed.

F2: I found no case where the drain loop is wrong.
- `c.down` is written before `provisioned` closes, so the reader goroutine reads it only after the close.
- Nothing but `requestLease` reads the channel.
- A lease cancelled during the drain is still handled by `queueLease`'s cancelled check.
- The existing test of a waiting lease still holds.
- The loop ends once the caller's lease requests stop arriving faster than they are queued, which is not a realistic stall.

Tool calls: none.
