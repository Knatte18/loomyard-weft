```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: checked whether each refusal, way forward, next step and test row the fix added can be reached and makes progress.

**MEDIUM: D3's carry-over refusal**
- **Changed text:** "the sender takes the D1 entry whose SSH destination equals `gate.farm.ssh`, and when no entry or several match, the gate's farm down cause says so and names setting `gate.farm.peers` as the way forward."
- **Summary:** This way forward may not clear the refusal, and it fires before the approvals that lines 72-74 name as the way forward.
- **Evidence:**
  - `gate.farm.ssh` is written by `lym gate farm pair --ssh` from the sender's view of the farm, such as `ssh://lymfarm@farm.lan:2222` (`internal/gateslot/template.yaml:90`).
  - The D1 entry's destination comes from the serving machine's own offer (D1, D2). The serving machine cannot know the sender's host name, the port proxy or the URL form, so exact equality will often fail.
  - Nothing says that setting `gate.farm.peers` stops the sender resolving `gate.farm.ssh` as the first peer. The refusal can stay after the operator follows the way forward.
  - Before any approval no D1 entry exists. In that state "no entry matches" holds, so the cause names `gate.farm.peers` instead of the install, approvals and setup-script steps of D3 lines 72-74.
  - The D1/D3/D4 acceptance row has the same gap: "a `gate.farm.ssh` that no entry or several entries match keeps the run here with `gate.farm.peers` named as the way forward".

**MEDIUM: D5 acceptance row for the SSH transport**
- **Changed text:** "It also pins that a farm-user run under `gate.farm.transport: ssh` takes and finishes a run through `lym farm entry`, driven with `SSH_ORIGINAL_COMMAND` set for each command word".
- **Summary:** The row cannot be built as stated.
- **Evidence:**
  - Under the SSH transport the server reaches the listener only through sshd's reverse forward on the pinned port (D5).
  - `internal/testkit/farmkit` has no SSH, transport or forward support at all; a grep for ssh, transport and forward in `farmkit.go` and `probes.go` finds nothing.
  - So driving `forward` with `SSH_ORIGINAL_COMMAND` prints the ready line, but no forward carries the server's dial. The row needs either the direct transport, or a farmkit stand-in for the forward that the row names.

**MEDIUM: D7's failure cause when every connected peer reports a cap of 0**
- **Changed text:** "Such a run fails only when no listed peer that can take it is connected or expected, with a cause naming the way forward: connect a listed peer, or `lym peer keep-off --remove &lt;row&gt;`; a `farm` run fails the same way."
- **Summary:** In the state the fix adds, the way forward points nowhere useful.
- **Evidence:**
  - The peer is already connected but reports a cap of 0 through serving off, a revoke or its own keep-off, so "connect a listed peer" makes no progress.
  - The cause should name the peer's cap of 0 and its reason, which arrives as the Provision down cause, and the step on that peer: `serve on`, approving again or removing its keep-off.
  - A `farm` run of a row that is not kept off "fails the same way", so its cause names `lym peer keep-off --remove &lt;row&gt;`, which does not apply to it.

**LOW: the `port &lt;origin&gt;` command word**
- **Changed text:** "`port &lt;origin&gt;`, for which it prints the loopback port the D1 record pins for that hub of the peer".
- **Summary:** No refusal or way forward is stated for a hub that is not accepted, or one whose pin is newer than the last setup-script run.
- **Evidence:**
  - Ports are pinned only for hubs D4 accepts. The entry's stated refusal is per peer ("refuses a peer D4's policy file does not approve"), so `port` for a hub that approved peer is not accepted for has no stated answer.
  - A hub accepted after the last peer setup script run has a pinned port, but sshd still refuses its forward because the key line lacks its `permitlisten`.
  - With `ExitOnForwardFailure=yes` (`internal/gatecli/farmssh.go:358`) the forward just fails. Only the serving side's `approve` names rerunning the script; the sender's forward cause does not.

**LOW: the refusal of any other command**
- **Changed text:** "It refuses any other command, naming those command words as the way forward."
- **Summary:** The client is lym's own sender, so this way forward does not help the sender most likely to hit it.
- **Evidence:** A sender of an earlier build still sends `bash` with a program on stdin (`internal/gatecli/farmssh.go:310-338`, `farmmachine.go:272-296`) and cannot send the command words. The step that makes progress is installing the new `lym` on the sender (D9).

No throwaway repositories created.

Calls:
- Grepped `internal/testkit/farmkit` for ssh, transport and forward support, and read `gate.farm.ssh`'s form in `internal/gateslot/template.yaml`. Context named farmkit's files but not whether it supports the SSH transport, and did not show the key's documented destination form.
