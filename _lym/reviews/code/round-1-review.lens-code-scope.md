```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the Goal's Change bullets in the decision record.

**Decisions.** The record has no `Added after Discussion` entries. Its Goal lists four Change bullets:
- **G1, gate panel:** show only the page's hub; ended runs only within a short window and under a small cap, failed or blocked ones first.
- **G2, farm panel:**
  - list every farm machine;
  - a machine with no record of this hub is its own state, naming the pair command;
  - a record that fails to read shows as an error, never as unpaired.
- **G3, inbox:**
  - count and list only `SessionCauseAsk`;
  - give an asking item a way to its session.
- **G4, farm state:** tell an idle listener from one that runs and cannot reach the farm; say "farm down" only for the second.

**Changes and what they trace to.**
- **C1** traces to **G1.** In `gateruns.go`, `Render` reads only `request.Hub`. `gateRunsWindow` is 2h, `gateEndedCap` is 10, and `endedRank` sorts failed and blocked runs first, before the cap is applied.
- **C2** is forced by C1. The hub filter, `gateHubParam` and the `Hub` column in the gate-runs table are removed, along with the `Hub` field in `gateRows`.
- **C3** traces to **G2.** `gatecli.FarmMachines` replaces `FarmMachinesOfHub`, which brings:
  - `FarmMachine` with `PairedWithHub` and `RecordCause`;
  - the `listsHub` extraction, shared with `hubFarmMachines`;
  - the `viewcli/readFarm` rows;
  - `FarmMachineRow` gaining `SSHAddress`, `Paired` and `RecordCause`;
  - the `farm.html` unpaired row with the pair command and the cause row.
- **C4** is forced by C3. `checkMachine` now requires `row.Paired`. Otherwise the throttle could act on an unpaired machine that is now listed.
- **C5** is forced by C3. `connectedRow` considers only paired machines.
- **C6** traces to **G2.** The farm state and switches render only when a machine is paired with the hub (`HubPaired`). The "No farm machine is paired with this machine" text is forced by C3's machine-wide listing.
- **C7** traces to **G4.** `readFarmState` returns `idle`, `down` or `up`. `farm.html` shows a note for the idle state. `header.go` and `header.html` show `FarmState` in place of `gate.farm != nil`.
- **C8** traces to **G3** (count and list). `askingSessions` keeps only `SessionCauseAsk`, so `OperatorCount` stops counting idle sessions.
- **C9** traces to **G3** (a way to the session). It adds:
  - the `open-pane` action running `reed window .`;
  - `InboxItem.Strand` and `InboxItem.key()`;
  - matching an asking item by strand in `checkAction`;
  - `runproc.HubOwner` as owner and the prime as `actionDir` for an empty slug;
  - the `inbox.html` form.
- **C10** is forced by C1, C3, C7 and C8/C9. The edits to `docs/hub-view.md` and `doc.go`, and the new and changed tests, are what those changes make stale.

**Decisions and the changes that build them.**
- G1 is built by C1 and C2.
- G2 is built by C3 to C6.
- G3 is built by C8 and C9.
- G4 is built by C7.
- Every decision is built, and no change is unrequested scope.

**Findings**

1. **LOW · class `scope` · `internal/hubview/farm.go`, `readFarmState`**
   - **Summary:** a hub whose last listener failed to bind, with no listener running now, reads as `down`. G4 asks for "farm down" only for a listener that runs and cannot reach the farm.
   - **Evidence:** in diff piece 003 (lines 289–296), `if !live &amp;&amp; record.BindCause == "" { return farmIdle ... }`, so `!live` with a `BindCause` falls through to `DownReason`. That returns `BindCause` first (`internal/farmlisten/state.go:135-136`). `docs/hub-view.md` states the same rule ("or when the last listener's bind failed", diff piece 001 lines 37–38).
   - **Judgement:** this may be a sound reading, since a failed bind is a real fault. But it departs from G4's literal two-way split, and no commit trailer or record entry explains it. Leave it to the handler to accept or reject.

Tool calls: none. Throwaway repositories created: none.
