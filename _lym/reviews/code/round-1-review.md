---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: internal/machinecli/farmserver.go#startOwnUserServer
    summary: the accepted-hub gate runs after unitStartsOf, so a failure to resolve the units or the state directory still shows a failed farm_server on a machine that serves no peer's hub
    fix: "In internal/machinecli/farmserver.go, split unitStartsOf so the peer record is read first (keeping its read-failure outcome and way forward as they are) and the units and state directory are resolved in a second step. In startOwnUserServer, return nil on record.Mode != peerengine.ModeOwnUser, record.ServingOff or !acceptsWork right after the record read, before the units and state directory are resolved; startPeerService takes the same two steps, gated on record.PeerService. Add a row to TestStart_StartsTheFarmServerOnlyWhileItServesAPeerAsThisUser only if newStartDeps lets a row make d.units fail; unverified: whether it does, since the test deps' units seam was not read."
    origin: lens:code-correctness
  - id: F2
    severity: LOW
    class: consistency
    location: docs/gate-farm.md:414
    summary: the doc still says lym machine start starts the own-user farm server through its unit with no mention of the new accepted-hub condition
    fix: "In docs/gate-farm.md line 414, change the sentence to say that `lym machine start` starts the farm server through its unit when an approved peer has a hub this machine accepts work for, and leaves one that serves already alone."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: decision
    location: internal/peercli/start.go#keepAndStart
    summary: on a machine like Neve, `lym peer start` and the enabled farm-server unit at boot still start the own-user server and run its swap probe, and `lym peer start` exits non-zero on it; a hub approved later on a machine without a usable unit gets no server until the next start
    fix: "Not fixable inside this task's scope, which the Goal limits to `lym machine start`. The run's parent chooses: accept the gap, or file a board note to gate keepAndStart's OwnUserServer start and unit keep on an accepted hub too, and to have `lym peer approve` start the own-user server (or name `lym machine start` as its next step) when it adds a machine's first accepted hub. Evidence: internal/peercli/start.go keepAndStart sets serveOwnUser from mode and ServingOff alone and returns an error when OwnUserServer fails; lymnet/farmserve/units.go OwnUserServerUnit is WantedBy=default.target; internal/peercli/approve.go starts no process."
    origin: handler
  - id: F4
    severity: NIT
    class: consistency
    location: internal/peercli/start.go:259
    summary: the outside-unit message promises the unit takes over at the next `lym machine start`, which no longer holds on an own-user machine with no accepted hub
    fix: "In internal/peercli/start.go line 259, end the message with \"and the unit takes over at the next boot, or at the next `lym machine start` while this machine accepts a peer's hub\"."
    origin: lens:code-affected-set
---

The diff makes the change the Goal asks for.
`startOwnUserServer` now returns nil when no approved peer has an accepted hub, so on Neve `lym machine start` runs no farm probe and shows no `farm_server` outcome.
The exit code was already untouched by a process failure, and `start_test.go` pins that.
The new row `APeerWithNoAcceptedHubStartsNone` loads the unit as `enabled-inactive`, so before the fix it would have reached the probe and failed.
The rows that still start the server now accept a hub, so each fails for the reason its name gives.

### [LOW] Unit and state-dir resolution failures still report a farm server the machine does not use

**Location:** internal/machinecli/farmserver.go#startOwnUserServer
**Issue:** `unitStartsOf` resolves `d.units()` and `d.stateDir()` before the new `acceptsWork` check runs, so on a machine that serves no peer's hub such a failure still shows a `failed` `farm_server`. Goal bullet 2 says a part the machine does not use must not show up as a failure.

### [LOW] docs/gate-farm.md states the old start condition

**Location:** docs/gate-farm.md:414
**Issue:** The own-user section says `lym machine start` starts the farm server through its unit, with own-user serving on as the only condition. The diff added the accepted-hub condition to `doc.go` and the Long help, but not to this doc.

### [LOW] Other paths still start the own-user server on a machine that serves no hub

**Location:** internal/peercli/start.go#keepAndStart
**Issue:** `keepAndStart` keeps and starts the own-user server whenever the mode is own-user and serving is on, so `lym peer start` on Neve still runs the swap probe and exits non-zero. The unit it enables is `WantedBy=default.target`, so it also probes at every boot. Before this diff, `lym machine start` brought the server up even with no accepted hub. Now a machine with no usable unit that approves its first hub afterwards has no server until the next `lym machine start` or `lym peer start`, and `lym peer approve` says nothing about that. The Goal covers only `lym machine start`, so these gaps are the parent's to accept or file as a note.

### [NIT] peer start's outside-unit message names a takeover that may not come

**Location:** internal/peercli/start.go:259
**Issue:** The message says the unit takes over "at the next boot or the next `lym machine start`", but on a machine with no accepted hub the start no longer touches the unit.

## Focus verdicts

- `len(peer.Hubs) > 0`: this matches how the rest of the code reads "this machine accepts work from that peer". `Peer.Hubs` is documented as the hubs this machine accepts work from the peer for, `KeyLines` grants port forwarding on the same test, and `policyOf` passes `Hubs` through. `Peer.Mode` is the peer's own serving mode, so the gate is right to ignore it. Not a defect.
- First hub accepted after a start: covered by F3. On a systemd machine the enabled unit starts the server at boot and `lym peer start` starts it too, so only a machine without a usable unit is left without a server.
- Other paths that reach a non-serving machine: the peer service is a part a sender uses, and its gate is unchanged. The units and state-dir failures are F1, and `lym peer start` and the boot unit are F3.
- Other prose: `doc.go`, the Long help and the `FarmServer` field comment were updated. `docs/gate-farm.md:414` (F2) and `peercli/start.go:259` (F4) were not. `docs/overview.md:424` and `docs/gate-farm.md:436,463` still hold.
- The shortened Long help: it dropped "to a subordinate id with the home directory masked" and one "so" to fit `maxLongBytes`. What is left is true and still says when the server starts and what happens on a machine that cannot confine a run. The dropped detail stays in `docs/gate-farm.md`. A commit message that does not list dropped help words is not a defect.
- `start_test.go` rows: each still fails for the reason its name gives; see the opening paragraph.

## Rejected

- No other item was raised and then rejected. The code-scope lens found no finding, and every change traces to a Goal bullet or is an edit such a change forces.
