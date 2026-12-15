```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

- **`gatecli.FarmMachinesOfHub` replaced by `FarmMachines`.**
  - Callers: `viewcli/farm.go` and `viewcli/farm_linux_integration_test.go`. Covered.
  - Other references in Go, docs, templates and yaml: none left (grep).
  - Its old assertions in `farmthrottle_test.go` (paired dirs for hub a, empty for hub c) are held again by `TestFarmMachines_ListsEveryMachineWithItsPairingOfTheHub` (none, paired, unpaired and unread cases). Covered.
- **`hubFarmMachines` now goes through `listsHub`.** Callers are `farmmachine.go:112` and `farmthrottle.go:234,369,543`. Behaviour is unchanged apart from a debug log key. Covered.
- **`readFarmState` signature and the up/idle/down states.**
  - Callers: `farm.go:172` and `header.go:170`, both updated.
  - Templates: `farm.html` and `header.html`, updated.
  - Docs: `docs/hub-view.md` header bullet and Farm section, updated.
  - Another renderer of the same listener state, reed's status bar (`gatecli.FarmBarLine` / `farmBarText`), still calls an idle listener `farm down`. Not covered (finding 1).
  - `gate status` (`gatecli/farm.go:660-688`) reports `DownReason` as a reason string. It is a status report with a reason, not a "farm down" label, so it is not flagged.
- **`header.go` `FarmUp` replaced by `FarmState`.** No other reader. No header test asserts the farm text (grep `· farm` in tests). Covered.
- **`FarmMachineRow` gains `SSHAddress`, `Paired` and `RecordCause`; `checkMachine` now requires `Paired`.**
  - The only test fixtures that build rows are in the new `farm_test.go`.
  - The viewcli integration throttle flow pairs a real machine, so `Paired` is true there.
  - The CLI throttle verb already restricts to `hubMachines`.
  - Covered.
- **`connectedRow` now considers only paired machines.** Its one caller is `farm.go:207`. Covered.
- **Farm panel messages.**
  - "No farm machine is paired with this hub" became "…with this machine": `server_test.go` updated, `docs/hub-view.md` updated.
  - The new message "not paired with this hub; way forward" is asserted in `farm_test.go`.
  - `actions.go:201` keeps "is paired with this hub" for the throttle refusal, which is still correct.
  - Covered.
- **Gate-runs panel.**
  - `gateHubParam` / `gate-hub` and `gateRow.Hub` removed: no references left in Go, html, js or docs.
  - `gateRows` signature: the integration test caller is updated.
  - Docs: the table row and `doc.go` are updated. The Gate runs section's sentence "a farm run of another hub's worktree is left out, since that hub lists it" still holds.
  - Test: the ended rows' tier, host and state are no longer asserted. Not covered (finding 2).
- **Inbox `KindAsking`.**
  - The cause filter in `viewcli` `askingSessions` is used by `readAsking` for both pair and prime.
  - `OperatorCount` takes the filtered items without change.
  - The item key moved to `InboxItem.key()`. It is used by the inbox panel flights and by `checkAction`. `serveEnd` looks a flight up by the posted key string and is unaffected. The old `asking/&lt;slug&gt;/0` keys exist only in flights held in memory or restored, so nothing reads them.
  - Docs: the inbox table row and the actions table (`open-pane` row, "the actions above the `run-` ones") are updated.
  - Tests: `inbox_test.go` and `runspanel_test.go`.
  - `docs/research/gui-contents-research.md:129` still defines A6 as "waits on a dialog no one answers". It is a dated study, not something this change acts on, so it is not flagged.
  - Covered.
- **The `open-pane` action and the PATTERN-hub-view rule** ("action runs a lym verb as a child from `actionTable`"). The action is an `actionTable` entry, a child of `reed window .` started without session env, and `TestCheckRunAction` holds it. Covered.
- **Declared PATTERN changes:** the directive declares none. Nothing to check.
- **Commit messages:** each of the three commits carries a `Root-Cause:` trailer naming the defect its diff changes. There is no `Pattern-Departure:` trailer, and none is needed.

**Findings**

1. **MEDIUM, consistency.** `internal/gatecli/farmthrottle.go:339-381` (`farmBarText` / `FarmBarLine`).
   - Summary: reed's status bar still shows `farm down` for a hub whose listener is not running. The diff now calls that state `idle` in the hub view's header and farm panel, and the amended Goal's change bullet says "say 'farm down' only for the second". The operator sees the two contradict.
   - Evidence: `farmthrottle.go:381` returns `farmBarText(err == nil &amp;&amp; record.DownReason(live) == "", …)`, and `farmlisten/state.go:137-138` makes `DownReason(false)` non-empty for a listener that is not live.
   - Fix: give the bar the same three states, or record why the bar keeps the two-state reading.
2. **MEDIUM, consistency.** This is a check the test loosened with no `Loosened-Check:` trailer. `internal/hubview/gateruns_test.go`, `TestGateRows_ShowTheHubsRunsInFlightAndItsLatestEnded`.
   - Summary: the old test asserted an ended row's tier, host, state and in-flight flag (`"landed": {"tier1", "here", "passed", false}`). The new test checks only the ended rows' names, and the `Render` check matches only `&lt;td&gt;broken&lt;/td&gt;`. No test now pins an ended row's tier, host or outcome state.
   - Evidence: the diff at `003-internal-hubview-part1.diff` lines 802-821.
   - Fix: assert the `broken` row's tier (`tier0`), host (`here`) and state (`failed`) in the same test.

**Tool calls**

1. A grep for `FarmMachinesOfHub`, `gate-hub`, `FarmUp`, the "paired with this hub" text, and the callers of `readFarmState` and `connectedRow`. My context had only the diff and some definitions, not all references.
2. A grep for test fixtures that build `FarmMachineRow`, tests using asking keys, stale doc wording, and gatecli's farm field. I needed the callers and readers beyond the diff.
3. `farmthrottle.go:325-385` and a grep of docs for farm up/down wording. This is reed's bar, which renders the same listener state outside the diff.
4. `docs/hub-view.md:200-230`, the Gate runs section, which the diff does not show whole, to check for stale wording.

I created no throwaway repositories.
