# Route the verbs that need reed's tmux server through a lym daemon outside the tent

`tmux-verbs-outside-tent` · Task · sketch, reed, shuttle, creel

Decision record: [Sketch](decision-tmux-verbs-outside-tent.md)

Depends on: [`pattern-lym-files-confined-state`](design-pattern-lym-files-confined-state.md), [`tent-policy-prob-followup-5959d9`](design-tent-policy-prob-followup-5959d9.md), [`tenter-in-lym-binary`](design-tenter-in-lym-binary.md), [`tenter-placeholders-state-probe`](design-tenter-placeholders-state-probe.md), [`tented-token-expiry-restart`](design-tented-token-expiry-restart.md), [`gate-slot-inherit-any-holder`](design-gate-slot-inherit-any-holder.md), [`creel-cross-hub-reply-sender`](design-creel-cross-hub-reply-sender.md), [`shuttle-run-record-stale-save`](design-shuttle-run-record-stale-save.md), [`reed-down-kills-shared-server`](design-reed-down-kills-shared-server.md)

lym verbs a session runs reach reed's tmux server directly, through `$TMUX_TMPDIR` or `/tmp/tmux-<uid>` (`internal/reedengine/socketfile.go`):
`lym shuttle await-forks`, `shuttle run`, `agent` and `open`, loom's agent steps, burler, webster,
and `lym gate test` handing a red verdict to a fixer (`internal/gatecli/detachfixer.go`).
A tented session that reaches the tmux socket can send keys to any pane, whose shells run outside every tent,
and so run any command unconfined.
Granting the socket to a tent hands it every pane; withholding it breaks those verbs.

## Idea

A tented session gets no tmux socket.
Each verb that needs reed's tmux server asks a lym daemon outside the tent,
which takes a narrow set of requests, such as start this strand, list these strands or wait on these forks,
checks each against the asking session's run and role, and never types arbitrary text into a pane.
The Discussion settles which daemon carries it, the request set, and how a request names its caller.
