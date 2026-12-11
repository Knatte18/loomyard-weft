```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every refusal, way forward, next step and test row the round-1 fix introduced can be carried out from the state it names and leads somewhere.

**MEDIUM: D2's revival bullet, D8's receiver bullet and D8's tier0 test row ask `RevivalWrap` for something it cannot reach.**
- Changed text, D2: "A revival through `shuttleengine.RevivalWrap` … passes the account the revived run's record names".
- Changed text, D8: "`RunState.Tented`, which the revival path through `RevivalWrap` … also writes for the session it starts".
- Changed text, the D8 test row: "a revived receiver whose revival ran under tenter is tented".
- Summary: the rewrite `RevivalWrap` installs gets only the stored line and returns a line. It has no run directory or run record to read an account from or to write `Tented` to, so as written neither the step nor the test row can be carried out.
- Evidence: `internal/shuttleengine/tenter.go:153` has the signature `RevivalWrap(dirs, worktreeRoot, paneDir, filter) func(line string) (string, error)`. `internal/reedengine/lock.go:85` has `SetRevival(rewrite func(line string) (string, error))`.
- What's missing: the decision needs to name where the run record comes from, such as a run-directory argument or a different writer.

**MEDIUM: D1's "so those run from outside a tent" names a step with no way to carry it out.**
- Changed text, D1: "A push or pull-request write a tented `lym loom land` makes …, and the comment-and-close of a tented `lym board intake` …, are refused by the routes, so those run from outside a tent."
- Summary: nothing in the record moves these steps outside a tent or gives their refusal a way forward. A tented land or intake gets the proxy's route refusal, not a lym line saying how to proceed. The Open risk only says the step loses the write "until that step runs outside the tent".
- Evidence: `internal/loomcli/landingdeps.go:580-588` (`PushTask` calls `pairteardown.PushRun` directly) and `internal/boardcli/intake.go:486,532` (`CommentAndClose` is called in-process). Nothing in D1 sends these to the pusher or to a host-side verb.

**LOW: D2's new registry refusal names no way forward.**
- Changed text, D2: "A start refuses an account directory that is neither the default account's nor a numbered account in lym's account registry".
- Summary: the line next to it requires a way forward for the no-account refusal, but this new refusal names none. One exists: `lym claude account register <n>`.
- Evidence: `internal/shuttleengine/claudeengine/accountverbs.go:90,121` already name `lym claude account register` as the way forward for an unregistered number.

**LOW: D8's new way forward, "relaunch the receiver under tenter", does not lead anywhere in every case where D8 refuses.**
- Changed text, D8: "relaunch the receiver under tenter, with tenter on its `PATH`".
- Summary: a relaunch runs under tenter only while the receiver's hub has `shuttle.tenting` on. Two cases miss that:
  - Across hubs, the receiver's hub may have the switch off, and the sender cannot relaunch it.
  - In the same hub, a sender tented only by its network namespace while the switch is off gets a way forward that cannot tent the receiver.
- Evidence: in `internal/shuttleengine/tenter.go`, `launchWithTenter` returns the launch unchanged when `!on`. D8's cross-hub bullet gives the posted-back refusal no way forward of its own.

Tool calls:
1. `grep` of `claudeengine/accountverbs.go` and `reedengine`: to see whether a way forward for registering an account exists, and what the revival rewrite receives. My context had neither.

I created no throwaway repositories.
