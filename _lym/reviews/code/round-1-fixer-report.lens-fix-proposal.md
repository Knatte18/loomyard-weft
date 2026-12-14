```yaml
lens: fix-proposal
outcome: reported
```

Task: check whether the review's proposals, as the fixer carried them out, break anything (fix-proposal lens).

1. **LOW** — F6 proposal (`logger.Warn` in `throttleOf`), combined with F2's read on every tick.
   - **Changed text:** `internal/gatecli/farmthrottle.go` `throttleOf`, and `e.farmThrottle()` at the top of the `placeTier` loop in `internal/gatecli/farmchoice.go`.
   - **Problem:** with one unreadable `throttle.json`, a waiting gate call now logs the same warning once per `choiceInterval` (1s) for the whole wait. Before, the throttle was read once per placement. `FarmBarLine` also logs it at Warn on every bar push.
   - **Evidence:** the `FarmBarLine` doc comment still says "A part that cannot be read is left out or reads as down, logged at Debug, since the bar is display only", but its `throttleOf` call now logs at Warn.
   - **Limit:** this needs a corrupted record, and `off` rewrites it.

I found no other breaking case in F1, F2, F4, F5, F7, F8 or F9. For F1, a case mismatch in the host name could in principle make the new drop loop remove the hub from the record it had just written, on a case-insensitive filesystem. `ssh -G` lowercases host names (`FooBar.invalid` came out as `foobar.invalid`), so it is not reported as a finding. I did not check IPv6 literals.

Throwaway repositories created: none.

Tool calls:
- `grep` of `resolveSSHTarget` and `parseSSHConfig` in `farmssh.go`: my context did not show how the farm machine's host name is derived.
- `ssh -G -F /dev/null` on a mixed-case host: my context did not show whether ssh lowercases it (the second, IPv6 command in that call only printed usage).
