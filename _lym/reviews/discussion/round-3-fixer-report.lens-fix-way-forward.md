```yaml
lens: fix-way-forward
outcome: reported
```

Task: check the ways forward that this round's change set introduced (fix-way-forward lens).

**LOW**: D4 policy-file sentence "Every `lym peer` verb that changes any of those rewrites the file in the same step."
The verbs that write the file can fail, and no way forward covers that failure.
On a farm-user machine the file sits in a directory the peer setup script makes. D4 says it is "in a directory the peer setup script makes."
If `approve`, `serve` or `keep-off` runs before that script has run once, the verb has no directory to rewrite the file in. The record names no refusal and no way forward for this case.
The record does name a later step: D5's `approve` and `revoke` name the operator's run of the script, and D4 says a farm-user machine serves a peer only once the script has run since that approval. So the state recovers, but nothing says what the verb does at the moment it cannot write.
Suggested change: say that the verb records the change in the D1 record and names running the peer setup script, which writes the policy file.

**LOW**: D5 F7 sentence "The sender's reverse forward names no listen host … changes to that form."
A sender on an earlier build still asks for `127.0.0.1:<port>`, and sshd refuses that against `permitlisten="localhost:<port>"`.
Its ssh runs with `ExitOnForwardFailure=yes` (`internal/gatecli/farmssh.go`, `farmForwardCommand`), so it exits before `lym farm entry` runs.
So that sender never sees D5's refusal "for a sender of an earlier build … installing this build's `lym` on that sender".
It sees only its own old forward-failure cause, and nothing points it at the install that would fix it.
Before this fix the forward was refused too, so the fix did not make this worse, but the fix's text now settles that this path is refused.
Suggested change: state that an earlier-build sender's forward is refused by sshd and that its way forward is D9's release install. Its start and package probes, which do reach the entry, already name that install.

The change set's other ways forward reach a state that makes progress:
- D5's `port` refusal names `lym peer approve --hubs`. That verb rewrites the policy file under the new D4 sentence, so `port` then answers.
- A forward that sshd refuses after a new hub is pinned is covered by D5's existing down cause, which names a run of the peer setup script.
- D7's keep-off refusal now reads its rows from the policy file, which the keep-off verb rewrites, so `lym peer keep-off --remove <row>` takes effect on the farm user's server.

Tool calls made: none. My context already held the changed text and `farmssh.go`.
Throwaway repositories created: none.
