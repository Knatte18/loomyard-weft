---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/drain.go#waitOutSentRuns
    summary: "While the peer service waits to restart as another build, a hub with an active run keeps its farm connection and its listener keeps sending new runs over it, so the service takes new runs and a hub whose runs overlap keeps it waiting without end."
    fix: "Hold the sending side as HoldFarmRuns holds the farm side. Give peerservice.Hub (lymnet/peerservice/discovery.go) a field HoldRuns of the type func(ctx context.Context) (resume func(), err error), which has the hub's farm listener admit no new lease and start no new run, and returns once the listener relays none. In lymnet/farmlisten add both ends of it: the listener takes a hold connection on a local socket, and while one is open serveClient refuses a new lease and a further run under a held lease, with a refusal that names the restart, while a run whose request was already taken goes on; the hold answers once activeRuns() is 0 and ends with its connection. A hub with no live listener has nothing to hold. In drain.go replace the poll in waitOutSentRuns by one HoldRuns call per hub, all started at the beginning of the drain, end that hub's farm connections once its hold answers, and call the resumes with the one drain already returns, after the connections ended. Wire the field in cmd/lym/hubfacts.go where Runs is set now, and delete Hub.Runs, farmlisten.RelayedRuns and sentRunsPoll if nothing else reads them. An older listener that does not know the hold must not stop the restart: warn, and wait for its recorded ActiveRuns as today. Change the 'Another build' section of lymnet/peerservice/doc.go to match. Extend the subtest EndsForARestartOnceAnotherLymIsInstalledAndTheRunsItCarriesEnded in lymnet/peerservice/discovery_test.go for the hold, and the listener's existing drain test in lymnet/farmlisten with a lease asked for during a hold. Unverified: which of the listener's two sockets can tell a hold from its usual first message, since the opening of a connection on the farm socket was not read to its end."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/serverkeeper.go#gather
    summary: "A put-in release whose server takes longer than the two-minute bound is recorded as failed while its server lives on and then serves; the record is never lifted, so lym peer list says the farm stays down while it serves, and the keeper does not start the server again after a reboot."
    fix: "In serverKeeper.act, after gather, lift the failed release with peerengine.LiftFailedRelease(k.steps.Dirs) and set facts.failed to 0 when facts.serving && facts.failed != 0 && facts.running >= facts.failed: a server that serves that release or a newer one disproves the record. facts.running is the serial the live server writes in its status record (PeerRuns.Release, lymnet/farmserve/peerruns.go), and gather reads the failed record only in farm-user mode, so own-user mode is untouched. Add the case to the flow in internal/farmlive/ownfarmserver_integration_linux_test.go that already reads the failed record: write a failed record of the serial the server serves and wait until the keeper has removed it."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmlisten/state.go#DownReason
    summary: "The new way forward says that lym peer list on the farm machine names what keeps its server down, but the list names only a failed put-in release, refused releases, unreadable records and lacking root steps; a failed start probe or any other failed start of either serving mode reaches the peer service's log alone, and the base text's pointer to the probe is gone."
    fix: "In the len(s.Farms) == 0 case of DownReason, replace the last clause, which says that `lym peer list` on the farm machine names what keeps its server down, by one that promises only what is there: `lym peer list` on the farm machine names a release that failed or was refused and a lacking setup script, and the installed `lym farm --probe` there lists every failed start probe. The probe mode still exists (lymnet/farmserve/modes.go, RunMode). Update the expected text of the row NoFarm in lymnet/farmlisten/state_test.go. Unverified: whether the probe needs `-own-user` on a machine that serves as its own user; read the flag's text in RunMode and name it for that mode if it does."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-sole-parsers.md:28
    summary: "The sole-parsers list still names the farm lacking-package notice with farmLackingWarning and recordFarmLacking, both of which this diff deleted."
    fix: "Delete line 28 of pattern/PATTERN-sole-parsers.md, the bullet that opens with: A hub's farm lacking-package notice. A grep for both names over internal, lymnet, cmd, pattern, docs and PATTERN.md finds that line alone."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-leaf-packages.md:217
    summary: "PATTERN-leaf-packages.md and docs/overview.md still say that farmcore decides the farm server's starts, which this diff removed from the package and from its package doc."
    fix: "In pattern/PATTERN-leaf-packages.md line 217 write \"the listener's starts\" in place of \"the listener's and the farm server's starts\", and in docs/overview.md line 313 write \"the listener's starts\" in place of \"the listener's and farm server's starts\"."
---

# Review of the farm that starts its own server, round 1

The diff builds the decision record's goal except for one part of D7, the restart of a peer service as another build.
The rest of D7, D14, D15 and the two additions of 2026-12-24 trace to code or docs that do what they ask.

Checks run on the committed tree:

- `lym gate test` at tier0 on `lymnet/farmserve`, `lymnet/peerservice`, `lymnet/peerengine`, `lymnet/farmlisten`, `internal/peercli`, `internal/gatecli` and `internal/machinecli`: 1825 passed, 0 failed, 66 skipped.
- `lym gate test --tier tier1` on `lymnet/farmserve` and `lymnet/peerservice`: 488 passed, 0 failed, 1 skipped.
- `go vet` on `farmserve`, `peerservice`, `peerengine` and `farmlisten` of the `lymnet` module: clean.

`internal/farmlive` holds no tier1 test, so the live release flow was read and not run.
F1 and F2 were traced through the code and not reproduced.

### [BLOCKING] A draining peer service still takes new runs from its own hubs

**Location:** `lymnet/peerservice/drain.go`, `waitOutSentRuns`

**Issue:** D7 says of the restart: "It first takes no new run and waits until no run it relays is active."
`HoldFarmRuns` holds new grants on this machine's own farm server, but nothing holds the runs this machine's hubs send.
`waitOutSentRuns` skips a hub with an active run, so that hub's farm connection stays open.
`draining` is read only where a connection opens (`farmconn.go:135`, `farmconn.go:371`, `farmkeep.go:102`).
The hub's listener is not told: `admit` in `lymnet/farmlisten/drain.go` refuses only on the listener's own drain,
so a second gate call leases over the open connection, and `startRelaying` raises the count the poll reads.
On a hub where several worktrees run gates, the count may never read 0 at a poll, and the service stays on the old build.
The restart subtest uses one run that ends and offers no run during the wait, so it passes.

### [MEDIUM] A failed release record outlives a farm that serves

**Location:** `lymnet/farmserve/serverkeeper.go`, `gather` and `start`

**Issue:** `startEntryServer` returns an error once two minutes pass and leaves the server it spawned running.
`start` then records the release as failed and clears `putIn` and `unproven`.
When that server serves a moment later, `decideServerStep` leaves it, and only the first start of a newer put-in release or `lym peer start` lifts the record.
`lym peer list` then reports that "this machine's farm stays down" for a farm that serves.
Once that server ends, as at a reboot, `failed != 0` keeps it down, also when it has since taken a newer release from the share itself.

### [MEDIUM] The way forward for an unconnected farm names a list that does not hold the cause

**Location:** `lymnet/farmlisten/state.go`, `DownReason`

**Issue:** The text says "`lym peer list` on the farm machine names what keeps its server down".
`addFarmReleases` names a failed put-in release, refused releases and records that do not read.
Every other failed start is an error that `serverKeeper.keep` logs, so an operator who follows the text finds nothing.
The base text named the start's log and `lym farm --probe`, which "lists every cause"; the diff dropped both.

### [MEDIUM] A pattern entry names a parser and a writer the diff deleted

**Location:** `pattern/PATTERN-sole-parsers.md:28`

**Issue:** The bullet names `farmLackingWarning` and `recordFarmLacking`, which no Go file holds any more.
No code breaks the rule, so this is a stale rule text and not a violation of one, which is why it does not block.

### [LOW] Two texts still give `farmcore` the farm server's starts

**Location:** `pattern/PATTERN-leaf-packages.md:217` and `docs/overview.md:313`

**Issue:** The diff took that decision out of `farmcore` and out of the package's own doc.
It stands in `decideServerStep` in `lymnet/farmserve` now, and these two descriptions were left behind.

## Rejected

- `lens:code-correctness` 3, a failed read of a hub's run count counts as no run in `waitOutSentRuns`: the code states this choice in its warning, the record is replaced by a rename so a reader sees no partial write, and waiting on a record that never reads would hold the restart for good.
- `lens:code-scope` 2, the failed release record is written in `lymnet/farmserve` and not in `lymnet/peerservice`: the peer service's process writes it, from the server steps the same goal places in `lymnet/farmserve`, so the behaviour is the one asked for and a move would only split those steps.
- `lens:code-scope` 1 is the same defect as F1 and is merged into it.
