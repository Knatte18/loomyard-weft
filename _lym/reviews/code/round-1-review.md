---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/slackengine/relay_test.go:1236
    summary: The board entry asks for a test that starts the relay through one of the three callers on a hub whose daemon is down; the diff only tests the starter with a stubbed startCreel, so a caller that drops or nils the daemon start goes uncaught.
    fix: "Two choices for the run's parent. (a) Accept the gap: the parent records a `No test seam` entry saying the callers reach the in-area branch only through slackengine's productionStarter, whose inside-area answer comes from areaengine's real host check with no seam a caller's test can set, so the starter-level rows in TestEnsureRelay stand in for the caller test. (b) Build what is missing: a seam that lets a test in internal/orchcli, internal/fabriccli or internal/beamcli run relayStarter, StartRelay or ensureSlackRelay as inside an area, then a test through one of them on a hub whose creel daemon is down, asserting the daemon answers afterwards. Unverified: whether any existing kit can fake the area check for a whole process; none was found in this review's reading."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/slackengine/start.go:314
    summary: "On the prime dobby's tick inside an area, EnsureRelayWhileAway now dials (and if need be spawns) the creel daemon on every tick while a button is on, even when the presence is terminal and no relay is asked for; a failing daemon start turns each such tick into a tick error that the old path did not raise."
    fix: "In ensureThroughArea, split the status switch so the `!status.Configured` case and the `whileAway && status.Presence != PresenceSlack` case return before the daemon start, then run the `len(forwarding) > 0` daemon start, then return OutcomeLive for `status.Live`. Keep the daemon start before the live check so a live relay whose daemon died still gets it back. Update the ensureThroughArea doc comment's 'whatever the status' sentence to say the start is skipped for a hub that is not configured and, while away, under a presence other than slack. Add a row to TestEnsureRelay's inside-an-area table that runs whileAway with a status seam reporting a terminal presence and asserts no creel step; this needs StarterWithArea, or a sibling export in internal/slackengine/export_test.go, to set the status seam, which today no export sets (unverified that an existing export does)."
---

### [MEDIUM] The caller-level test the board entry asks for is not built

**Location:** `internal/slackengine/relay_test.go:1236`

**Issue:** The entry's idea ends "with a test that starts the relay through one of them on a hub whose daemon is down" (`_lym/discussion/decision-record.md:14`).
The diff's only test is `TestEnsureRelay`'s inside-an-area table, which drives the starter through `StarterWithArea` with a stubbed `startCreel` and never reaches `relayStarter` (`internal/orchcli/start.go:653`), `StartRelay` (`internal/fabriccli/anchordeps.go:288`) or `ensureSlackRelay` (`internal/beamcli/dobbydeps.go:1191`), nor `creelcli.StartHubDaemon`.
The change description (`_lym/landing/summary.md:29-31`) names this as the writer's own choice, and no `Added after Discussion` entry or commit trailer licenses it.
A caller passing `nil` would compile and pass every test, then panic at `start.go:320` inside an area.
The callers reach the in-area branch only through `productionStarter`, whose `inside` seam is the real host check, so whether to accept the narrower test or build a seam is the parent's call.
The code-tests lens raised the same gap as a coverage finding; it is merged here.

### [LOW] The dobby tick starts the creel daemon while the operator is at the terminal

**Location:** `internal/slackengine/start.go:314`

**Issue:** `ensureThroughArea` now starts the daemon before the status check whenever a button is on (`start.go:319-323`).
For `EnsureRelayWhileAway`, called on each prime dobby tick (`internal/beamcli/dobbydeps.go:631`), that means a creel dial every tick while presence is terminal and no relay is asked for.
Before the change this path returned `OutcomeTerminal` with no daemon call.
A daemon start that fails now makes each such tick fail; the loop goes on and logs the failure once per episode (`internal/dobbyengine/loop.go:734-739`), so the cost is a dial per tick and a spurious tick-failure episode, not a stopped dobby.
For `lym slack start` and `lym slack away` the "whatever the status" order matches the removed `startCreelForAreaRelay`, which the entry's idea of "the same daemon start" covers; only the while-away gate is new ground.

## Rejected

- A nil `startCreel` panicking in `ensureThroughArea` (focus 1): only `EnsureRelay` and `EnsureRelayWhileAway` call `ensure` on `productionStarter`, both set the seam, and `StopRelay` and `SpawnRelayFromIntermediate` never reach `ensure`; no production path reaches it nil.
- A caller passing the wrong hub's location (focus 3): each closure's location supplies the same `HubPath` its geometry is built from (`location`, `acting`, `prime`).
- A changed error or outcome for `lym slack start` and `lym slack away` (focus 5): the forwarding read error is still returned unwrapped, the daemon error keeps its wrap text, and with no button on no daemon start and no relay request happen, as before.
- Stale docs (focus 6): `internal/slackcli/doc.go` and `internal/slackengine/doc.go` match the code, and no other doc, spec, stencil or `pattern/` file names where the daemon start happens.
- Test economy of the rewritten subtest (focus 7): its three rows are distinct behaviours (start order, no button, failed start) in the existing test, and the old assertion became stricter, not looser.
