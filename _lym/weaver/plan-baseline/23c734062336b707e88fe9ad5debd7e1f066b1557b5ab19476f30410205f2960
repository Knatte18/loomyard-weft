# Card 9 — Creel's daemon mounts the strand broker

**Edit:**
- `internal/creelcli#daemonOptions`

**Extends:**
- `internal/creelcli/doc.go`
- `internal/creelengine/doc.go`

**Uses:**
- `internal/creelcli#wireReed`
- `internal/creelcli#newHubDelivery`
- `plan:internal/strandbroker#New`
- `plan:internal/strandbroker#Deps`
- `internal/creelcli#TestDaemonOptions_FallBackAfterTheModulesStaleBound`

**After:**
- `4-creel-broker-verbs`

**Intent:**
D1: creel's daemon carries the broker, filled in `daemonOptions` the way `Delivery` is.

`daemonOptions` sets `Broker: strandbroker.New(strandbroker.Deps{...})` with the hub path, `proc.ParentPID`, and `Wire` as a closure over this package's worktree wiring:
the reed engine `wireReed` builds and the shuttle runner the delivery's `wireShuttle` builds over it, with the real outside, both read per call from the worktree's configs.
`creelengine` still imports neither reedengine nor shuttleengine; `strandbroker` does, from creelcli's side of the seam.
The wiring is one field; `PATTERN-test-only-code`'s reachability guard sees the handler reached from `main` through it, and no tier0 test starts a daemon with a peer in a reed pane, so it takes no test.
`TestDaemonOptions_FallBackAfterTheModulesStaleBound` keeps passing unchanged.

`creelcli`'s doc gains a paragraph: the daemon mounts the broker over each worktree's reed and shuttle, the broker places a caller by kernel credentials and its pane's identity record, and the scope rules of D4.
`creelengine`'s doc broker section, from card 4, gains the sentence naming creelcli as the seam's filler.

The run also files D9's note, once, in the `closed-area` project, with `lym board`'s note verb:
creel places a mail sender through the strand name in `reed.json`, which a tented session can rewrite to post as another strand, an orch's included;
the note proposes placing mail senders through D2's identity record.
It is a note, never a task, and no card promotes it.

**ImpactSummary:** daemonOptions gains one field; every existing option and its test stand as they are.
