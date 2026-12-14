# Card 9 — the farm panel with its throttle, farm and placement switches

**Create:**
- `plan:internal/hubview#FarmFacts` -> `type FarmFacts struct`
- `plan:internal/hubview#FarmMachineRow` -> `type FarmMachineRow struct`
- `plan:internal/hubview#farmPanel` -> `type farmPanel struct{}`
- `plan:internal/hubview#farmPanel.Smallest` -> `func (farmPanel) Smallest() Size`
- `plan:internal/hubview#farmPanel.Render` -> `func (farmPanel) Render(w io.Writer, request PanelRequest) error`
- `plan:internal/hubview#throttleDurations` -> `var throttleDurations = []time.Duration{}`
- `plan:internal/viewcli#readFarm` -> `func readFarm(prime *lymcwd.Location, stateDir string) (hubview.FarmFacts, error)`
- `plan:internal/viewcli#TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` -> `func TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds(t *testing.T)`
- `internal/hubview/templates/farm.html`

**Edit:**
- `internal/hubview#Hub`
- `internal/hubview#panels`
- `internal/hubview#actionTable`
- `internal/hubview_test#TestServer`
- `internal/hubview/static/view.css`
- `internal/hubview/doc.go`
- `internal/viewconfig/template.yaml`
- `internal/viewcli#readHub`
- `internal/viewcli#listHubs`
- `docs/hub-view.md`

**Uses:**
- `plan:internal/gateslot#ReadFarmThrottle`
- `plan:internal/gateslot#FarmThrottle.On`
- `plan:internal/gatecli#FarmMachinesOfHub`
- `plan:internal/dobbyengine#GateHostOverrides`
- `internal/hubgeom#TaskSettingChain`
- `internal/viewcli#startBuiltServer`
- `internal/viewcli#postAction`

**After:**
- `2-gateslot-farm-throttle-reader`
- `4-dobbyengine-gate-host-overrides`
- `7-hubview-action-runner`

**Intent:**
D8's farm panel for the page's hub, and its three switches as rows of card 7's action table.

The panel (`farm`, smallest tile 4×2, `templates/farm.html`) shows:
- the farm up or down from the hub's listener state record, with the way forward `lym gate test` while `gate.farm.enabled` is on and the listener is down;
- `gate.farm.enabled` with the farm switch, and, while it is on, the prime's `beam.gate_host` with the placement picker, `auto` or `farm-first`, and the beams and tasks whose own value overrides the prime's;
- one row per farm machine paired with the hub, by the name `lym gate farm throttle status` lists, with its throttle and end time, its slots and holders from the listener's queue report, and its throttle switch with a duration picked beside it;
- the queue; a holder of another hub shows without its name;
- for a hub no farm machine is paired with, one line saying so with the way forward `lym gate farm pair --ssh ssh://<user>@<farm machine>:2222` from the hub's prime, as `pickFarmMachine`'s refusal names it; a nil `ReadFarm` reads the same.
A machine row whose throttle record does not read shows its cause and keeps its throttle switch, whose `throttle-off` rewrites the record, as `lym gate farm throttle status` names for it.
A tile of two rows shows the farm's state, the switch and one line per machine.

`FarmFacts`, read by viewcli's `readFarm` through the new `Hub.ReadFarm func() (FarmFacts, error)`:
- `Enabled bool` from `gateslot.LoadConfig` over the prime's config dirs;
- `GateHost string`, the prime's own `beam.gate_host`, through `dobbyengine.LookupGateHost(hubgeom.TaskSettingChain(prime, prime.WorktreeName))`;
- `Overrides` from `dobbyengine.GateHostOverrides` over the head place of `hubgeom.TaskSettingChain(prime, slug)` for each local beam and each board task;
- `Machines []FarmMachineRow` from `gatecli.FarmMachinesOfHub(stateDir, prime.HubPath)`, each with `gateslot.ReadFarmThrottle(dir)` read at now, a record that does not read carrying its cause.
The listener's state and queue come from `readFarmQueue` and `farmlisten`, as the gate-runs panel reads them.

The switches, each one `lym` child in the hub's prime, owner `runproc.HubOwner`, with no lock of the view's own:

| Action | Verb run | Checked |
|---|---|---|
| `throttle-on` | `gate farm throttle on <machine> --for <duration>` | the machine is one of `FarmMachinesOfHub`'s names; the duration one of `throttleDurations` (1h, 2h, 4h, 8h) |
| `throttle-off` | `gate farm throttle off <machine>` | the machine as above |
| `farm` | `config gate --set farm.enabled=<true|false> --why <why>` | the value `true` or `false` |
| `placement` | `config beam --set gate_host=<auto|farm-first> --why <why>` | the value `auto` or `farm-first` (`beamsetting.GateHostAuto`, `beamsetting.GateHostFarmFirst`) |

Off writes `false`, which the gate reads before any placement (`internal/gatecli/farmroute.go`) and which drains the listener; on writes `true` and starts no listener, so the panel shows the farm down with the way forward until the hub's next `lym gate test`.
Each switch redraws from the state its write left at the next refresh, never from the click; a running child disables it and offers the end action, as an inbox item's does.
`panels` registers `farm`, and the shipped `view` template's Now layout tiles it: inbox 8×4 at (0,0), hubs 4×4 at (8,0), gate-runs 8×3 at (0,4), farm 4×3 at (8,4).
The template still holds the Now layout alone (D16).

Docs: `docs/hub-view.md` gains the `farm` panel's row in the panels table and a section on its switches, and the Now layout's sentence names the farm tile.
`doc.go` of `internal/hubview` names the panel and its seam.

Tests:
- `TestServer` (tier0) gains a subtest `FarmPanelOfAnUnpairedHub`: `/h/aa/p/farm?l=now&w=4&h=3` for a hub whose `ReadFarm` returns `FarmFacts` with no machine answers 200 with the unpaired line naming `lym gate farm pair`.
  It adds well under 0.1 seconds to one tier0 run.
- `TestViewFarm_SwitchesRunTheirVerbsAndAHungChildEnds` (tier1, package `viewcli`, Linux-only) runs the built `lym view serve --action-wait 1s` with `LYM_STRAND_NAME=ly:orch` in its environment, over a hubforge hub and a state home whose `farm-machines/septim-2222/machine.json` lists the hub, the record a pairing leaves, written as gatecli's own throttle tests write it.
  - (D8) posts `throttle-on` for `septim-2222` with `2h`: `gateslot.ReadFarmThrottle` of that directory holds an end about two hours on, and the panel's next refresh shows the row throttled until then; posts `farm` `false`, then `true`: `gateslot.LoadConfig` reads `false`, then `true`; posts `placement` `farm-first`: the prime's `beam.gate_host` reads `farm-first`.
  - (D9) takes the hub's board write lock and posts `farm` `false`: the answer shows the switch still running, its actions disabled and the end action offered; `/proc/<pid>/environ` of the child the hub's `runproc` record names holds no `LYM_STRAND_NAME` while the server's own holds it.
    It writes bytes that do not parse as YAML over the board dir's `gate.yaml` and frees the lock, so the child's write refuses at the parse: the panel's next refresh shows the child's refusal on the switch, and its record is gone.
    It restores the config, takes the lock again, posts `placement` `auto`, posts the end action for it, and sees the child gone, its record removed and the switch enabled.

**ImpactSummary:** New farm panel, template, seam and four action table rows in hubview, one viewcli reader over gateslot, gatecli and dobbyengine exports, and the shipped Now layout gains a tile.

**Commit:** 9: hub view: the farm panel with its throttle, farm and placement switches
