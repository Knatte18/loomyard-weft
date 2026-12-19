# Card 18 — creelcli-shared-hub

**Create:**
- `plan:internal/creelcli#newHubRig` -> `func newHubRig(t *testing.T, hub *hubforge.Hub) *rig`
- `plan:internal/creelcli#rig.peerHub` -> `func (r *rig) peerHub(t *testing.T, hub *hubforge.Hub, shortname string) *rig`
- `plan:internal/creelcli#rig.asStrand` -> `func (r *rig) asStrand(t *testing.T, strand creelengine.Strand) string`

**Edit:**
- `internal/creelcli#TestCreelCLI`
- `internal/creelcli#rig`

**Delete:**
- `internal/creelcli#newRig`
- `internal/creelcli#newHookRig`
- `internal/creelcli#rig.addHub`

**Uses:**
- `internal/creelcli#rig.startDaemon`
- `internal/creelcli/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** D4's rig and D5's placement of `TestCreelCLI`'s subtests, in `internal/creelcli`'s internal test files, since every test file there is `package creelcli`.

The rig stays in `cli_test.go`.
`newHubRig` takes the hub its caller copied through `internal/hubforge` and builds the rig over it, as `newRig` does today past its `hubforge.CopyHub` call: geometry, fake delivery, daemon and client clocks, the ready Slack bridge and the client seam with its own registry directory, restored at cleanup.
`rig.peerHub` is `addHub` past its `hubforge.CopyHub` call: it takes a hub its caller copied, writes `shortname` as that hub's shortname with `fabricengine.WriteShortname`,
and returns a rig over it with its own fake delivery and daemon clock, no Slack bridge, and the receiver's client clock, leaving the process-global client seam as the receiver set it,
so the cross-hub step's two hubs share one client clock as they do today.
Neither builds a hub (D4), so each step's hub copy stays a call site of its own and D7's cap counts it.
`rig.asStrand` sets the strand-name variable to the strand's name, makes the test process its pane and lists it in the fake delivery; it replaces the bodies `newHookRig` and the `orchRig` closure repeat.
The fake delivery holds one strand list, which each listing replaces whole, so `asStrand` leaves the calling step's strand alone in it.
`newRig`, `newHookRig` and `rig.addHub` are deleted; the `orchRig` closure inside `TestCreelCLI` goes too.
The comment on the `rig` struct's `bridge` field, which says a rig made by `addHub` has none, names `peerHub` instead.
`newSmokeHub`, `newBrokerHub` and `newStubbedDelivery` stay unchanged (D4), and so does every helper of `smoke_helpers_test.go`.

`TestCreelCLI` stays tier1 and serial, as its comment says.
Each subtest is placed by its line in `cli_test.go` exactly as the decision record's D5 places it:
the steps D5 puts on the shared hub and daemon run in order under one group subtest over one `hubforge.CopyHub` and one started daemon, each on pair slugs of its own;
each step D5 places apart copies its own hub through `hubforge.CopyHub` inside the step and builds its rig with `newHubRig`, starting its daemon only where D5 says it has one;
the cross-hub step (`:620`) copies its second hub itself and builds its rig with `peerHub`, and each `hubs` step (`:491`) keeps a fresh registry and copies the hubs it records, naming each through `peerHub`;
the no-hub steps build no hub.
A shared-hub step relies on no strand an earlier step listed, and lists only its own strands with the test process's pid, since the daemon resolves a caller's pane by pid;
the steps D5 places there with the daemon (`:689`, `:1595`, `:1826` and `:2176`) each set their own list today or need none, and those with no daemon (`:663`, `:679` and `:1079`) list none.
A step moved onto the shared hub keeps every assertion it holds today; the D5 conditions for sharing hold for each, since D5 places only steps that assert no literal id or empty log, set no start option, add no pair, hold no lock, set no delivery-wide fault, await no clock wait and use no program mailbox.
No subtest is deleted here; card 19 makes the deletions.

**ImpactSummary:** Test-only in `internal/creelcli`: three builders give way to two rig constructors over a caller's hub, and `TestCreelCLI`'s steps share one hub where D5 places them; no production code changes.
