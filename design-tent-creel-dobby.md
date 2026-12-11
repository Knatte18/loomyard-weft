# Alert on tenter budgets, budget tented Slack posts, and refuse tented-to-untented creel mail

`tent-creel-dobby` · Task · feature, creel, dobby, slack, shuttle, docs, pattern

Decision record: [Sketch](decision-tent-creel-dobby.md)

Depends on: [`tent-credentials-out`](design-tent-credentials-out.md), [`tent-github-writes`](design-tent-github-writes.md), [`creel-cross-hub-followup-213ce0`](design-creel-cross-hub-followup-213ce0.md)

Filed from the Sketch `area-network-policy`.

Takes: D6, D7 and D8 whole, the docs on the split's work as a whole, and both PATTERN changes. D6 follows `watchTenterPolicy` (internal/dobbyengine/tenterpolicy.go): a tenting reader of `network.proxy.events` beside `DeclaredPlaceholders`, wired in beamcli/dobbyprime.go, alerting through `Deps.Notice` and `KnockOffDeps.Slack`. creelengine may not import shuttleengine or reedengine (seam_enforcement_test.go), and orchengine imports creelengine, so the receiver's `RunState.Tented` and `orchengine.State.RunDir` reach creel through a new seam that internal/creelcli/daemon.go wires. The sender's namespace is read beside SO_PEERCRED in peer_linux.go. D8's step that `RevivalWrap` writes `RunState.Tented` in the run record its strand GUID finds is built here, on the lookup tent-account-dir lands. D7's key ships in creelconfig's template.yaml and is named through `configengine.KeyName`; slackcli/hook.go's `replyHook` warns once a day.
Delivers: the dobby's budget alerts with per-destination offsets and the daily host-kind cap; creel's daily Slack byte budget for tented senders; creel's refusal of tented-to-untented mail in the same hub, across hubs at the confirm with the post-back, and across machines by envelope drop; RevivalWrap writing `RunState.Tented`; docs/overview.md's tenting section and rows and docs/slack-app.md's credential directory; PATTERN-tent-exits (new, with pattern/PATTERN-tent-exits.md) and the changed PATTERN-agent-addressing.
Exports: the tenting events-path reader, whose production caller is beamcli's dobby wiring in this part; creelengine's tented-receiver seam, whose production caller is creelcli's daemon wiring in this part; `creel.tented_slack_daily_bytes`, read by creelengine in this part.

The part changes these packages:

- internal/creelengine (about 950 changed lines)
- internal/creelconfig (about 30 changed lines)
- internal/creelcli (about 60 changed lines)
- internal/slackcli (about 80 changed lines)
- internal/dobbyengine (about 250 changed lines)
- internal/beamcli (about 80 changed lines)
- internal/tenting (about 60 changed lines)
- internal/shuttleengine (about 30 changed lines)
- docs (about 80 changed lines)
- pattern (about 70 changed lines)
