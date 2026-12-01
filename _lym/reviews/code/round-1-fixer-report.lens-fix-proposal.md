```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each reviewer proposal the fixer applied as proposed (fix-proposal lens).

**LOW: F1, `provision` in `internal/farmlisten/provision.go` (`held.conn.Close()` and `return` in place of the end frame)**
- Summary: a GOROOT that can never be sent whole turns into an endless reconnect cycle.
- Evidence:
  - Closing the connection ends `mux.Serve`, then `drop` runs, and `serve` returns.
  - The farm redials after `redialFloor`. Its Hello still lacks the version, so `sendsGo` is true again, the same dangling link fails again, and the connection is closed again.
  - The listener records "no connected farm" and warns on every cycle. The farm is never marked down with a cause, because no ProvisionState ever arrives.
  - Before the change the farm kept a broken distribution. After it, the operator sees a flapping farm and no reason that names the GOROOT.
- Not a regression. The proposal is sound for the partial-keep defect, and the fixer could not have sent a down cause on a connection it had just closed.

**LOW: F7, `toolBelowFloor` after `forgetToolLines` in `internal/farmserve/provision.go`**
- Summary: a distro whose git or tmux sits below the floor repeats the install on every connection and never recovers.
- Evidence:
  - On each reconnect, `packagesToInstall` (via `state`) re-reads the tool line and finds it still below the floor, so it adds `git` or `tmux` to the install list.
  - That runs a full `apt-get update` and install every time, then returns the same down cause.
  - The proposal is correct that the farm must not report ready. The cost is repeated apt runs, which the way-forward text ("upgrade on the farm machine") does not mention.

I found nothing wrong with the proposals for F2, F8, F9, F10, F11, F12, F13, F14, F15, F16, F17 and F18 on reading.
- F11: `queueLease` is called with `c.mu` released, so the `answer` callback's `c.mu.Lock` cannot deadlock. `c.down` is written before the locked close, so readers see it.
- F2: `RemoveAll(target)` only runs for a directory with no `bin/go`, which no run can use.
- F10: the cleanup runs only after the server lock is held.
- F8: `takesProvision` is a pure rule. A real frame-level test of a protocol-2 farm was not possible without a race that can pass vacuously.

Further tool calls: none. My context already held every file I judged.
