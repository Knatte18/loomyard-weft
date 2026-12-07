```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out.

1. **BLOCKING (F1).** Changed text: `turnOnRemoteControlForStrand` in `internal/orchcli/remotecontrol.go`, its cross-hub branch after `!creelengine.IsOrchStrand(caller)`.
   - **Problem:** the proposed `IsOrchStrand` test also lets a numbered orch (`xx:orch-2`) of a trusted hub act on another hub.
   - **Evidence:** creel's cross-hub authority requires the exact role: `internal/creelengine/receive.go:296` has `name.Role != agentname.RoleOrch`. `IsOrchStrand` uses `agentname.MatchesRole`, which accepts `base-N` (`internal/agentname/agentname.go:333-342`). `PATTERN-agent-addressing` "Across hubs" says "authority goes only to the exact orch names of a hub whose repository name `creel.trusted_hubs` lists".
   - **Change:** in the `from.Shortname != parsed.Shortname` branch, also refuse unless `from.Role == agentname.RoleOrch`, and add a test row for `tst:orch-2`.

2. **LOW (F4).** Changed text: `internal/orchcli/doc.go`, # Remote control, "A command still without an outcome is reported queued and not queued again."
   - **Problem:** the proposal guards only `queueRemoteControl`. An RC click still queues a second command while one is pending.
   - **Evidence:** `turnOnRemoteControl` calls `c.injectRemoteControl("", pane.StrandName, name)` with no `pendingRemoteControl` read. The sentence follows text that covers both the click and `--strand`, so it reads as true of both.
   - **Change:** add the same pending check to the click path, or limit the sentence to `rc-on --strand`.

3. **LOW (F3).** Changed text: the empty-caller refusal, against `Annotations: ... AudienceOperator` on `remoteControlOnCmd`.
   - **Problem:** the verb is still listed for the operator, but an operator's plain shell, outside every strand pane, is now always refused with `--strand`.
   - **Evidence:** `if caller == ""` returns the refusal. `_lym/landing/summary.md`, Design decisions, still says "`rc-on` is now listed for the operator audience with `--strand`".
   - This follows the finding's scope argument. It needs only the audience listing or the summary reconciled, not the refusal undone.

I found no breaking case for the F2, F5, F6 or F7 proposals. Off Linux, F2 keeps the placement by working directory, so F3 refuses a caller who runs the verb from another hub's directory; that fails closed.

Tool calls:
- `grep` of `receive.go` and `agentname.go`: my context lacked creel's cross-hub trust predicate and the body of `MatchesRole`.

I created no throwaway repositories.
