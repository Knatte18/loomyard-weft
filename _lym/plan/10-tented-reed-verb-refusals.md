# Card 10 — Reed's, area's and orch's verbs with no broker request refuse inside a tent

**Edit:**
- `internal/reedcli#Command`
- `internal/areacli#attachClientCmd`
- `internal/areacli#placeWindowCmd`
- `internal/orchcli#commandOf`

**Extends:**
- `internal/reedcli/doc.go`
- `internal/areacli/doc.go`
- `internal/orchcli/doc.go`

**Uses:**
- `plan:internal/shuttleengine#NoBrokerRequest`
- `internal/orchcli#wireCLI`
- `internal/orchcli#remoteControlOnVerb`

**After:**
- `2-shuttle-brokered-runner`
- `5-shuttle-gate-through-seam`

**Intent:**
D6: a verb whose reed work no broker request covers, such as attaching, arranging windows or following clients, refuses inside a tent and names the host shell as the way forward.
Each refusal is `shuttleengine.NoBrokerRequest` naming the verb, so every such refusal carries the same way forward, and each is reached by running its verb from a tented pane (`tenting.Inside` true) with every earlier check passed.

- `reedcli`'s persistent pre-run refuses, inside a tent and before its early return for the window verbs, every verb that builds a reed engine or reaches a tmux server:
  the verbs that attach a client, arrange windows or follow clients (`attach`, `window`, `follow`, `place-window`, `arm-window`, `retile`, `switch`, `detach`), and those that read or change reed's server (`up`, `down`, `add`, `remove`, `status`, `resume`, `list`, `watchdog`, `button`).
  The socket-probe verb (`tenting.SocketProbeVerb`), which the tent check runs inside a tent to test that no socket is reachable, stays unrefused, as does every verb that reaches no server.
  A tented agent reads its strands through the broker's `list`, which `lym shuttle` and loom's verbs answer from (cards 2 and 5).
- `areacli`'s `attach-client` and `place-window` refuse inside a tent at the start of their RunE.
- `orchcli` holds no attach, window or follow verb (its verbs are registered at `internal/orchcli/cli.go:228`).
  `commandOf`'s persistent pre-run refuses inside a tent, before it calls `wireCLI`, only the verbs that reach reed's server: `status`, `stop`, `watch` and `move-account` through the wiring's strands, runner and reed bring-up, and `remote-control-on` through `creelcli.HubStrands`.
  No broker request lists an orch's strand table or holds its watcher.
  Every other orch verb, `resume-context`, `rules`, `refresh`, `distill` and `withdraw` among them, is wired and runs as today, since the orch's own session runs some of them from its hooks inside its tent and none reaches reed's server.

What it lets through: nothing; each branch turns a socket failure a tent would meet on D7's refused grant into a refusal naming the host shell.
Bound: the tent mark, which a process can clear, chooses only the refusal; the socket grant stays refused (D6's bound).
D8: outside a tent no branch runs, so every existing test passes unchanged.
The refusals guard nothing a socket failure would not already stop, and the decision record checks them by review, so this card adds no test.

Each package's `doc.go` names its in-tent refusals.

**ImpactSummary:** three CLI packages gain one in-tent refusal each at their verb entry or pre-run, each naming the verbs it covers; orch's hook and record verbs stay wired; no verb's behaviour outside a tent changes.
