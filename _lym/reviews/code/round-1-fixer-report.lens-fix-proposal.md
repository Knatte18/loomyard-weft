```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F1 and F2 proposals as the fixer carried them out.

No findings.

- **F1 (`Serve` retries transient accept errors):**
  - A listener closed for any reason other than `ctx` yields `net.ErrClosed`, which is not a timeout and matches none of the listed errnos. `Serve` still returns the error and `Supervise` still ends, so the retry cannot spin on a dead listener.
  - A `ctx` cancel during the backoff returns nil, the same result as the existing `ctx.Err()` check.
  - The retry delay and the `Episode` logging add no unbounded growth.
- **F2 (attach socket directory comes from the answer):**
  - The supervisor builds `TmuxSocketDir` from `cfg.AreaRoot` and `tmuxSocketDirName()`, the same pieces `DialBeneath` uses to reach the server's socket. The path the client dials therefore matches both the ruleset grant and the server's socket.
  - `target.socket` now carries only the hub key. The one other user of `attachTarget` is the attach client's own flag parsing, so the changed flag meaning breaks no caller. `area_test.go` uses its own `h.socket` and is unaffected.
  - `tmuxDirPrefix` is still used in `geometry.go`, so nothing is left dead.

Tool calls: none; the context already held every changed file.
