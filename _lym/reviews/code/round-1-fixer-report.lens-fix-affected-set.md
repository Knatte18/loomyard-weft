```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, covering whether the fix reached every site in each finding's set.

Findings left unchecked: F7 (a single site, not a set).

1. **LOW**: `internal/orchcli/remotecontrol.go#turnOnRemoteControl`, the RC click path (F4's set of repeat-queue sites).
   - The new `pendingRemoteControl` guard sits only in `queueRemoteControl`. The other caller of `injectRemoteControl` (`remotecontrol.go:168`, the click) still guards on the pane mark alone.
   - So a second click before the session connects, or a click after a pending `--strand` request, queues a second remote-control command into a connecting session.
   - F4's premise, "Only the pane mark guards against a repeat", still holds there. The review's `fix` key named only `queueRemoteControl`.

2. **LOW**: the new `pending-command` verb (F4's fix) is missing from the places that list the daemon's verbs and fields.
   - `internal/creelengine/doc.go:133-136` documents `awaits-reply` and `open-questions` but not `pending-command`.
   - In `internal/creelengine/protocol.go`, the `Request.Receiver` comment lists the verbs that read it ("post, forward, inject, interrupt, hold, release and withdraw, and the To filter of log") and omits `pending-command`.
   - The `Request.Command` comment says `Command` and `Argument` "make inject a command inject" only.
   - `Response.ID` is documented as the message or inject "the verb created or waits on", and `pending-command` does neither.

The F2, F3, F5 and F6 sets are covered: my grep for the old "no pane" and "already on" wording found no stale site, and `callerStrand` has one caller.

Throwaway repositories created: none.

Tool calls:
1. grep for the old no-pane and already-on wording (F3, F5): the context had no repo-wide search.
2. grep for `rc-on` and cross-hub wording in docs and contracts (F1): those sites were not all in context.
3. grep for orch-only command-inject wording (F6): `creelengine/doc.go` and the other sites were not in context.
4. grep for verb listings and the callers of `injectRemoteControl` and `callerStrand` (F2, F4): `creelengine/doc.go`'s verb section was not in context.
