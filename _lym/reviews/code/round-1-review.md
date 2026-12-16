---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/connection.go#beginProvision
    summary: "A keep-off refusal given to the Provision sticks to the connection, so `lym peer keep-off --remove` or a fresh pairing does not restore service until the farm reconnects."
    fix: "In internal/farmserve/connection.go record on the connection, under c.mu, that beginProvision answered down for AdmitRowKeptOff or AdmitRowUnnamed. In reportQueue, after each reread of the policy, close c.conn when that mark is set and admit() no longer returns either verdict, as judgeAgain closes a connection whose release key matches again. The dial loop then connects anew and the caller's Provision is met. Have queueReport hand reportQueue the admission instead of reading the policy twice. A fresh pairing handed through dialer.replace changes the row without closing the connection, and the recheck timer then finds it within maxPolicyRecheck. Extend an existing farmserve test of the policy recheck, or the kept-off row of TestBeginProvisionRefusesWhatItCannotMeet, with the removal: the connection ends once the policy no longer keeps the row off."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#placeRun
    summary: "A kept-off row still runs on this machine once a peer has granted the lease: a farm attempt's fallback, its rerun after no verdict and its budget re-run all take local slots without reading e.keptOff."
    fix: "In internal/gatecli/farmroute.go make each path after the grant honour e.keptOff. (1) In placeRun, when runFarm returns a fallback and e.keptOff is set, mark the granting peer failed and place the run again through placeTier, which needs the failed map passed in, until a peer takes it or failPlacement halts it. (2) In runFarm, where farmRerunCause names a cause and e.keptOff is set, make the one rerun on a connected peer placed the same way, and when none can take it, report the attempt as failed with failPlacement's way forward instead of calling rerunAfterFarm. (3) In rerunOnFarm, when e.keptOff is set, return the farmUnconfirmedCause cause instead of calling rerunOnLocalSlots. Two cases may keep running here, since the work cannot leave the machine: a fallback of runFarmAttempt that says the run cannot be sent to any farm (the localReason, staysLocal and frame-cap returns), and the tests runSkippedHere moves, which skipped for what the farm lacks. Give the first a field of its own on tierResult so placeRun can tell it from a lost lease, and name both cases in farmdoc.go. Add a case to TestPlaceTier_AcrossPeers, or one placeRun test, whose granted lease fails with a fallback under keptOff and which takes no local slot."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go#placeTier
    summary: "A failed request marks its peer failed for the whole run even when the failure is a brief refusal or a redial, so a short `serve off` can fail a kept-off run and a peer back from a redial is never tried again."
    fix: "In placeTier's failed-request branch in internal/gatecli/farmchoice.go, do not add the peer to failed while its farm reads as expected (errFarmExpected), holds a connection newer than the request, or reports a *farmRefusal: continue the loop with the decision awaitPeers gave, so another connected peer is weighed and the lost one returns as a candidate once it is up. For the window in which the farm refused the lease but its queue report still shows no refusal, give a run with no local candidate (keptOff or farmPinned) a second reading: read the farms each choice period for at least minPolicyRecheck of internal/farmserve plus one period before the peer counts as failed, and treat a refusal that appears as a brief one. internal/gatecli cannot see the unexported constant, so state the wait as a named constant of its own there. When every peer of such a run is failed, clear a mark whose farm has reconnected since the failure. Add rows to TestPlaceTier_FarmRequestLostWithTheFarm: a kept-off run whose request is refused before the report shows the refusal, and a first peer that redials while the second is up and then fails."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go#decideRoute
    summary: "A draining listener, as after a lym update or a change of the live peers, fails a kept-off or farm-host run at once, though its peers are connected or about to dial the next listener."
    fix: "In listenerLeaser.Farm of internal/gatecli/farmroute.go return the draining case and the not-live case without a BindCause as a distinct error that a run with no local candidate waits on. In decideRoute count a peer behind that error as Expected only when the run has no local candidate, so an auto run still goes here at once. In awaitPeers and in placeTier's ticker branch, while that error stands and no listener is live, call ensureFarmListener(e.location) again, which starts the successor once the drain has ended; its FirstDialGrace then bounds the wait. An ensureFarmListener error ends the wait and goes into failPlacement's cause with its way forward. A drain lasts until its active runs end, so print the drain cause in the waiting line. Add one row to TestAwaitPeers for a kept-off run over a draining listener; the restart needs a seam on execution beside farmLeaser."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/farmcore/route.go#DecideRoute
    summary: "A run with this machine as a candidate still waits for a down peer that is redialing, though D7 says that outside keep-off a peer that is down costs no dial wait."
    fix: "In DecideRoute of internal/farmcore/route.go count peer.Expected, like briefRefusal, only when decision.LocalCandidate is false, so a run with this machine as a candidate returns RouteHere when no peer is up. Change the TestDecideRoute row ARunWithThisMachineAsCandidateWaitsForAnExpectedPeer to want RouteHere with LocalCandidate true. In internal/gatecli/farmchoice.go remove farmExpectBound, the deadline and the local-candidate waiting line of awaitPeers, which nothing reaches then, and reword the comments of awaitPeers and placeTier. Give the redialing rows of TestAwaitPeers and TestPlaceTier_FarmRequestLostWithTheFarm keptOff go, so they still pin the wait and the second request; unverified is that each row still fails once that code breaks. Update the matching sentences of farmdoc.go and _lym/landing/summary.md."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmroute.go#placeRun
    summary: "The throttle is resolved per hub and not per peer, so a run granted on another peer is sized and recorded under the first peer's throttle, and a throttled second peer takes unthrottled runs."
    fix: "Give farmThrottle in internal/gatecli/farmthrottle.go the peer it answers for: take that peer's Destination from e.peer.Live, return no throttle for an own-user peer, and pick among the hub's paired farm machines the one whose record SSH names the same user, host and port by farmcore.ParseDestination, instead of throttleOf's first throttled machine. For a record with an empty SSH field match the machine name, the host and port joined by a dash; unverified is whether that name is taken from the destination as written or as ssh resolves it. In farmchoice.go drop peerThrottle and ask per peer in weighMachines, startWait and the lacksSlot test. Add the granting peer's name to placement, and in placeRun read the throttle of that peer for ThrottledUntil and runFarm, and none for a local grant. TestPlaceTier_AThrottleSetDuringAFarmWaitAsksAgainUnderIt sets no peer, so give it a live peer whose destination matches the record it writes. Drop the summary's line that the throttle applies to the first peer alone."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/chooser.go#ChooseMachine
    summary: "A peer with no run history weighs as a run time of zero when this machine has none either, the normal state of a kept-off row, so an unknown later peer beats the first listed one against gate.farm.peers order."
    fix: "In ChooseMachine of internal/gateslot/chooser.go, after the loop fills runs, replace each zero run time with the first non-zero run time among the other candidate peers in order, and do the same for localRun, then compute the finishes. With no run on any host all stay zero and equal, as the doc comment says. Extend that comment: a host with no run of its own or of this machine takes another candidate's. Add one TestChooseMachine row: this machine and the second peer have no run, the first peer has runs of 100 s, and the first peer is picked."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/peercli/list.go#keptOffStays
    summary: "`lym peer list` names the wrong set under keep_off_does_not_move: a hub reached through gate.farm.ssh alone is listed though keep-off moves it, while a hub with no approved or live listed peer, with no listen address or no farm language, and a root whose own gate_host is local are left out."
    fix: "In internal/peercli/link.go add to linkedHub the hub's gate.farm.ssh, its gate.farm.listen and whether its language row names a farm language (config.Language().Gate.FarmLanguage), and fill them in liveHubs. In keptOffStays of internal/peercli/list.go take the record instead of its entries, build farmcore.PeerFacts from it as resolvePeer in internal/gatecli/farmpeer.go does, and treat a hub as staying when it is not enabled, ChoosePeer's Bar is not PeerChosen, its listen address is empty or it has no farm language. Name the one cause that holds, with its way forward, in place of the joined sentence. In localBeamsOf also look up the prime's own setting through hubgeom.TaskSettingChain(prime, \"\") and dobbyengine.LookupGateHost, and name it as the root. On a localBeams error continue with the next hub and join the errors, so one hub's fault hides no other. Extend the keep-off subtest of TestPeerVerbs with a hub that has only gate.farm.ssh set and one whose listed peer is not approved."
  - id: F9
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmssh.go#startFarmOverSSH
    summary: "Only the chosen peer is ever handed a pairing that names the row, so a further farm-user peer with an earlier build's pairing refuses every run once it keeps any row off, and the way forward it prints never reaches it."
    fix: "Let `lym gate farm pair` hand the pairing to every live farm-user peer. Split the part of startFarmOverSSH that builds the pairing, waits for the forward and sends the handoff into a function that takes the farmcore.PeerEntry, and have startFarmOverSSH call it for the chosen peer as today. In internal/gatecli/pair.go, after the chosen peer's start, call it for each further entry of peer.Live that has a destination, and report a failure of one as a line naming that peer, never as a failed pairing. The same path carries a changed gate.scoper to every farm-user peer, whose stored row otherwise stays the old one. State in the help of pair and in docs/gate-farm.md that pair reaches every live farm-user peer. Unverified is whether the farm entry on a further peer starts a server for a hub it never served; farmserve's runEntry start path is the code to read first."
  - id: F10
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:139
    summary: "The farm document still says a gate call sends its runs to the chosen peer alone, and neither it nor docs/overview.md mentions `lym peer keep-off`."
    fix: "In docs/gate-farm.md replace the sentence at line 139 with placement over this machine and every connected live peer, ties inside the margin broken by gate.farm.peers order. Add keep-off to the verbs at line 142 that rewrite the peer setup script. Add a short passage under Peers on `lym peer keep-off <row>|all` and `--remove`: it covers this machine's own hubs and its peers' alike, such a hub's runs have no fallback here, and a tier a bar keeps here, beam.gate_host local and a hub with the farm off or no peer still run here, which `lym peer list` names. In docs/overview.md:402 add keep-off to the list of `lym peer` verbs."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/template.yaml:14
    summary: "The beam.gate_host comment and GateHostFarm's doc comment still say a farm run uses this machine while no farm is connected, but such a run now fails."
    fix: "In the gate_host comment of internal/dobbyengine/template.yaml replace the farm clause with: the slots of a connected listed peer alone, waiting for one expected to dial and failing when none is, and this machine only when the tier cannot go to a farm. In internal/beamsetting/beamsetting.go change the second sentence of GateHostFarm's comment the same way. Grep for other copies of the template's wording, such as a golden or a rendered settings doc, and change them too."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farm.go:275
    summary: "The `lym gate farm listen` help, farmdoc.go and two tmux-tier comments still describe runs going to the chosen peer alone or falling back here, against the changed package docs."
    fix: "In internal/gatecli/farm.go:275 and internal/gatecli/farmdoc.go:142 replace the sentence that starts `A gate call sends its runs to the chosen peer alone` with one saying that a gate call weighs the farm of every connected live peer. In the comment of tmuxTierRefusal at internal/gatecli/run.go:435 and in internal/gatecli/doc.go:205 replace the reason `a farm tier run falls back to this machine when the farm cannot take it` with one that holds: a farm run that ends with no verdict may be rerun on this machine."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmpeer.go#keptOffEntry
    summary: "With both the row and all kept off, each way forward names one entry, and removing it leaves the row kept off by the other."
    fix: "Make keptOffEntry in internal/gatecli/farmpeer.go return every entry of the record that keeps the row off, and have failPlacement name one `lym peer keep-off --remove <entry>` per entry. In the AdmitRowKeptOff case of admit in internal/farmserve/peers.go name each entry of policy.KeptOff that is the pairing's row or farmcore.KeepOffAll the same way. Add the both-entries policy as a row of TestAdmitNamesTheShareOrTheCauseAndWayForward."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmchoice.go#weighMachines
    summary: "While this machine's pool cannot be read, a kept-off run never moves from a peer that began refusing to another that is up, though this machine is no candidate for it."
    fix: "In weighMachines of internal/gatecli/farmchoice.go, when localQueue fails and localBarred is true, weigh the peers with an empty LocalQueue instead of returning early, and set the record's LocalUnread to the error. Unverified is that ChooseMachine's localWait takes a pool of 0 slots, since newSlotQueue was not read; if it does not, skip localWait when LocalBarred is set."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/gatecli/run.go:239
    summary: "When the farm listener cannot start, the call prints that the tiers run on this machine, but a kept-off row's and a farm host's runs now fail instead."
    fix: "In runTest of internal/gatecli/run.go print `so the tiers run on this machine` only when exe.keptOff is empty and exe.farmPinned() is false, and otherwise print that the tier runs that may leave this machine fail. Keep the cause in both."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmroute.go#listenerLeaser
    summary: "listenerLeaser now asks any live peer, but its comments and its wrong-peer message still call that peer the hub's chosen one."
    fix: "In internal/gatecli/farmroute.go word the comment of the peer field and the comment of Farm for the live peer the leaser asks, and change `and the hub's chosen peer is %s` in the wrong-peer error to `and the run asks the peer %s`. Grep the gatecli tests for the old wording and update any that assert it."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/peercli/verbs.go#refuseGrant
    summary: "keep-off is refused in a tent or under a strand with the words that this verb grants a peer access to this machine, which it does not."
    fix: "In refuseGrant of internal/peercli/verbs.go replace `this verb grants a peer access to this machine` in both cases with `this verb changes which work this machine takes or hands out, which is the operator's to decide`. Change the matching words of steerPeerGrantDeny in internal/shellguard/rows.go to cover keep-off, with no quote or backslash, and update each golden or instruction text that holds the old steer, which a grep for `grants a machine access` finds. Change `grant` in the Granting verbs section of internal/peercli/doc.go for keep-off to match."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/farmthrottle.go#farmBarState
    summary: "The status bar and the hub page judge the farm by the first peer alone, so they show it down while runs go to a second connected peer."
    fix: "Add to internal/farmlisten/state.go a method of State that returns an empty reason when DownReason(live) of the first peer, or of s.For(link.Peer) for any entry of Others, is empty, and otherwise the first peer's reason. Use it in farmBarState of internal/gatecli/farmthrottle.go and at internal/hubview/farm.go:237, and leave every reader that asks about one peer as it is."
  - id: F19
    severity: LOW
    class: consistency
    origin: handler
    location: internal/peercli/verbs.go#runKeepOff
    summary: "On a farm-user machine keep-off always tells the operator to run the peer setup script as root, though the policy file already took the change."
    fix: "In runKeepOff of internal/peercli/verbs.go add the note only when policyNote(written) is not empty, as that note joined to setupNote, the way runServe does, and drop the farmUserNote call. The keep-off subtest of TestPeerVerbs expects a note; unverified is that its harness has no policy directory, so check that it still gets one, and otherwise assert the note only for a machine that awaits its setup."
  - id: F20
    severity: LOW
    class: design
    origin: handler
    location: internal/gatecli/farmroute.go#awaitedDial
    summary: "A recent SSH start of the chosen peer's server makes every down listed peer count as expected, so a run with no local candidate waits up to a minute for peers that start never reached."
    fix: "In internal/gatecli/farmroute.go let awaitedDial's lastFarmStart clause count only for the hub's chosen peer, since startFarmInBackground starts that peer's server alone. Add a field to listenerLeaser saying its peer is the chosen one, set it in peerFarms from live.Name == e.peer.Name, and pass it to awaitedDial. The first-dial clause stays for every peer."
---

# Review of peer placement and keep-off, round 1

The pure decisions in `internal/farmcore`, the record, the policy, the verb and the shell guard do what the goal asks.
The gaps lie where a run or a connection outlives the first decision:
after a peer has granted a lease, after a keep-off is removed, and when the listener or a peer changes state while a run waits.

### [BLOCKING] A keep-off refusal outlives the keep-off on the held connection

**Location:** internal/farmserve/connection.go#beginProvision

**Issue:** `beginProvision` takes one Provision per connection, and for a kept-off row it calls `finishProvision(refusal)`, which sets `c.down`.
`queueLease` refuses every later lease from `c.down` before it reads the policy, and nothing resets it or closes the connection.
After `lym peer keep-off --remove`, the queue report drops its refusal, so the sender reads the peer as up.
Each request is then refused with the old text, and a kept-off row on the sender halts.
The row-unnamed refusal has the same fault, since `dialer.replace` closes the connection only when the farm's name changes.

### [BLOCKING] A kept-off row runs here after a peer granted the lease

**Location:** internal/gatecli/farmroute.go#placeRun

**Issue:** The goal asks for no local fallback for a kept-off row, and the diff applies that only up to the grant.
When `runFarm` returns a fallback, such as a lease a drain withdrew, `placeRun` leaves the tier to this machine.
An attempt with no verdict, a shortage or a crash goes to `rerunAfterFarm`, and a budget re-run the farm cannot run goes to `rerunOnLocalSlots`.
Both take local slots, and neither reads `e.keptOff`.

### [MEDIUM] One failed request rules a peer out for the whole run

**Location:** internal/gatecli/farmchoice.go#placeTier

**Issue:** The farm refuses a lease from the policy at once, but its queue report follows up to `minPolicyRecheck` later, or on the recheck timer.
A request in that window fails while the peer still reads as up, so the peer is marked failed and a kept-off run halts on a short `serve off`.
With two peers, one redialing while the other is up is marked failed without a wait, and it stays so after it is back.
The comment of `placeTier` and the change description both say such a request is made again on the same peer.

### [MEDIUM] A draining listener fails a kept-off or farm-host run at once

**Location:** internal/gatecli/farmchoice.go#decideRoute

**Issue:** `listenerLeaser.Farm` returns a plain error while the listener drains, so every peer counts as down and the route is to fail.
A drain follows each update of the lym binary and each change of the live peers.
The peers are still connected or will dial the next listener, and D7 fails a run only when none is connected or expected.
These runs fell back to this machine before the change.

### [MEDIUM] An auto run still waits for a peer that is down

**Location:** internal/farmcore/route.go#DecideRoute

**Issue:** D7 says: "Outside keep-off, placement weighs connected peers alone, so a peer that is down costs no dial wait".
With no peer up and one redialing, `DecideRoute` returns `RouteWait` for a run that could run here, and `awaitPeers` holds it up to `farmExpectBound`.
A test row pins that behaviour, and the change description states it as kept.
No ruling or added entry licenses it.

### [MEDIUM] The throttle follows the hub and not the peer

**Location:** internal/gatecli/farmroute.go#placeRun

**Issue:** `placeRun` passes `throttle.on()` to `runFarm` and records `throttled_until` whichever peer granted the lease.
A run on the second peer is so sized by the first one's throttle.
`throttleOf` returns the first throttled machine among all the hub's paired ones, so a throttle on the second peer alone is charged to the first.
With an own-user peer first, `farmThrottle` returns none, and a throttled second peer takes full load.

### [MEDIUM] A peer with no history wins as if it ran in no time

**Location:** internal/gateslot/chooser.go#ChooseMachine

**Issue:** `Expected` falls back to this machine's runs alone, and a kept-off row leaves none here after a day.
A second peer with no run of the tier then weighs as 0 s against the first peer's 100 s and takes the run, against the listed order.
Its lease request also sends 0 expected seconds, which misleads the farm's queue report.

### [MEDIUM] The list names the wrong hubs and beams

**Location:** internal/peercli/list.go#keptOffStays

**Issue:** `namesPeer` reads `gate.farm.peers` alone.
A hub with only `gate.farm.ssh` set has a live peer through `ChoosePeer`, so keep-off moves it, yet it is listed as staying.
`RunBar` keeps a hub here when its listed peers are unapproved or not live, when it has no listen address, or when its row names no farm language.
None of those is listed.
`hubgeom`'s `localBeams` skips the main worktree, so a root with `beam.gate_host: local` is not named either.

### [MEDIUM] Further farm-user peers never get the row

**Location:** internal/gatecli/farmssh.go#startFarmOverSSH

**Issue:** Placement weighs every live peer, but the pairing goes to the chosen one alone.
A further farm-user peer keeps the pairing an earlier build stored, which names no row.
Once that machine keeps any row off, it refuses all of this hub's runs, and the `lym gate farm pair` its refusal names never reaches it.
An own-user peer is not affected, since `RelayFarmLink` writes the row at each link.

### [MEDIUM] The farm document describes the old placement

**Location:** docs/gate-farm.md:139

**Issue:** The document says a further live peer's farm "is held and shown and takes no run until it is chosen", which the diff makes false.
It never mentions keep-off, and its list of verbs that rewrite the peer setup script lacks it.
`docs/overview.md` lists the `lym peer` verbs without it too.
The diff touches no file under `docs/`.

### [MEDIUM] The `farm` setting still promises a fallback

**Location:** internal/dobbyengine/template.yaml:14

**Issue:** The config comment says `farm` uses "this machine while no farm is connected", and `GateHostFarm`'s comment says the same.
Such a run now fails, so an operator who sets `farm` from that comment gets halted gate calls.

### [MEDIUM] Help text and package docs contradict the new placement

**Location:** internal/gatecli/farm.go:275

**Issue:** The `lym gate farm listen` help and `farmdoc.go:142` say runs go to the chosen peer alone.
`internal/gatecli/doc.go`, which the diff changed, says each connected peer is weighed.
`run.go:435` and `doc.go:205` give a fallback that placement no longer has as their reason.

### [LOW] The way forward names one of two entries

**Location:** internal/gatecli/farmpeer.go#keptOffEntry

**Issue:** With `go` and `all` both kept off, the sender says to remove `go` and the server says to remove `all`.
Either removal leaves the row kept off.

### [LOW] An unreadable local pool pins a kept-off run to its peer

**Location:** internal/gatecli/farmchoice.go#weighMachines

**Issue:** `weighMachines` returns no choice when this machine's pool cannot be read while the run waits.
A kept-off run does not need that pool, yet it cannot move to another peer until its request ends.

### [LOW] The listener's start failure promises a local run

**Location:** internal/gatecli/run.go:239

**Issue:** The line says "so the tiers run on this machine".
For a kept-off row or a `farm` host the tiers then fail, since no farm listener is running.

### [LOW] The leaser calls every peer the chosen one

**Location:** internal/gatecli/farmroute.go#listenerLeaser

**Issue:** The field comment, the comment of `Farm` and the wrong-peer error all say "chosen peer", which is wrong for each peer after the first.

### [LOW] The grant refusal does not fit keep-off

**Location:** internal/peercli/verbs.go#refuseGrant

**Issue:** The refusal says the verb "grants a peer access to this machine".
Keeping a row off grants nothing, so the reason is false for the verb that prints it.
The shell guard's steer has the same wording.

### [LOW] Status readers see the first peer alone

**Location:** internal/gatecli/farmthrottle.go#farmBarState

**Issue:** The status bar and the hub page call `DownReason` on the record as it stands, which answers for the first peer.
That was right while only the chosen peer took runs.

### [LOW] Keep-off asks for a root step it does not need

**Location:** internal/peercli/verbs.go#runKeepOff

**Issue:** `runKeepOff` uses `farmUserNote`, which always ends with the setup script's `sudo` line, though `SetKeptOff` has written the policy file.
`runServe` makes the same kind of change and adds that line only when the machine has no policy directory.
Running the script for nothing can also end the farm server, when the installed `lym` differs.

### [LOW] One peer's start makes every peer expected

**Location:** internal/gatecli/farmroute.go#awaitedDial

**Issue:** The start stamp belongs to the chosen peer's server, but `awaitedDial` reads it for each peer.
A run with no local candidate so waits up to `farmcore.StartRetry` for peers nothing started, outside the two graces D7 names.

## Focus entries

- **No local fallback:** F2 and F4 are the paths that break it; the first wait, the failed request, the cancelled wait and the upkeep form are settled as D7 asks.
  The exemptions hold, since `farmBar` runs ahead of `placeTier` and `RunBar` is unchanged.
- **Row in the pairing:** F9.
- **Serving side:** both modes read the right rows, since own-user mode points `PolicyFile` at the peer record, whose `kept_off` key is the policy's.
  A failed policy read approves no peer, so no lease passes. F1 is the one fault.
- **Grace handling:** F3, F4, F5 and F20. No run waits with no bound on one peer's state.
- **Waits that move:** wait records are removed and leases kept or released on every move. F6, F7 and F14 are the faults.
- **Refusal causes:** F1, F9 and F13 name ways forward that do not work in their case.
- **Verb and list:** the verb is refused and denied in both forms. F8, F17 and F19 are the faults.
- **Tests and docs:** F10, F11 and F12; the missing acceptance rows are under Rejected.

## Rejected

- A kept-off run whose toolchain or dependencies cannot be sent runs here (`code-scope` finding 2): D7 binds "every tier run that may leave the machine", and this one cannot leave it.
- Missing `internal/farmcore` rows for a barred tier of a kept-off row, `beam.gate_host: local` and the switched-off farm: `TestRunBar` pins each bar, and `RunBar` reads no keep-off, so new rows would repeat them.
