```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I checked each proposal the fixer carried out as proposed and found no case where it goes wrong:

- **F1 (lock and re-read under it):** a timed-out lock wait comes back as `runErr`. Each caller then judges the credentials file as before, so a holder that renewed still counts as a success. In the dobby keep, a lock held past `loginRenewalTimeout` costs the account at most one minute of back-off. Every tented path returns before it reaches the lock (`insideTent` comes first in `RenewLogin`, `RenewLoginAhead` and `RenewDueLogins`), so the lock under the guarded per-user state directory is never needed from inside a tent.
- **F9:** the ahead path runs only while `authFailed` is false. Clearing `noticed`/`failedAt` after a restart that worked ends a stale episode and drops no pending notice.
- **F10:** carrying over a prior entry while the end reads as not known keeps the account from being posted twice. A new login still shows a different end once it reads, so it is noticed again. An account that leaves the hub drops out because it is no longer iterated. A darwin login whose end stays unknown keeps the carried entry and posts nothing, which is harmless.
- **F5, F7 (docs):** the reworded table rule agrees across `beammodes.go`, `boardengine/doc.go` and `overview.md`. The overview's dobby text keeps the notice independent of the tenting switch, as the design says.
- **F8:** the doc matches the code. `accountverbs.go:228` prints `  login: ` + `loginStandingText`, and `accountverbs.go:159` says a login that ran out names its step and an unknown one says so.
- **F6:** a Re-login row pushed to a possibly public remote cannot be taken back, so one-way is right. `hub` covers the dobby tick and the board render, and the description validator accepted the change.

Throwaway repositories created: none.

Tool calls:
- grep of `claudeengine` for the account show `login:` rendering: my context did not hold how `lym claude account show` prints the line that F8's doc now describes.
