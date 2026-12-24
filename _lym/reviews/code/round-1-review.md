---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/farmkeep.go:120
    summary: "Two farm-enabled hubs of one machine that share an origin share one farmKey, so only one of them ever gets a farm connection to a peer, and nothing reports the other"
    fix: "Name the hub in the key. Add `Hub string` with the tag `json:\"hub\"` to `farmwire.PeerFarm` (lymnet/farmwire/messages.go:261) and a `hub` field to `farmKey` (lymnet/peerservice/farmconn.go). Set it from `hub.Name` in `openFarms` (farmkeep.go:120), from `pairing.Hub` in `takeFarmRequest` (farmconn.go:130), from `farm.Hub` in `localEnd` (farmconn.go:369), and from `key.hub` in the `PeerFarm` that `dialFarm` sends (farmconn.go:241). Have `sendingHub` take the hub name too and match it beside the origin, and add the name to `farmKey.warning`. Update the `PeerFarm` row of lymnet/farmwire/pairing_test.go:168. Cover it by a second hub of the same origin and another name in a farm connection flow the peerservice or cmd/lym tests already hold, not by a new top-level test. Unverified: whether each hub those tests build sets `Name`."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md:188
    summary: "The list of unbounded waits still describes three loops whose files are deleted (farmlisten/forward.go, farmserve/handoff.go, farmserve/link.go) and names neither the farm connection keeper nor the farm socket's accept loop"
    fix: "Delete the entries of `lymnet/farmlisten/forward.go`, `lymnet/farmserve/handoff.go` and `lymnet/farmserve/link.go`. Add one for the keeper in `lymnet/peerservice/farmkeep.go`: a wake signal or the end of a wait wakes it, each connection's wait goes from one second doubling to 30 seconds while none lasts, a try over SSH spawns one ssh, and with nothing to retry it has no timed wake. Add one for the accept loop in `lymnet/farmserve/farmsocket.go`, reading its wait after a failed accept from that file."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-lym-files.md:148
    summary: "The file placement rule still describes the PeerForwardsDirName directory, a name no Go file defines, and the stored pairings, which a server start now deletes"
    fix: "Delete the sentence that opens `Its subdirectory netdirs.PeerForwardsDirName` (lines 148-149). On line 151 drop `the stored pairings with their tokens, and`, so it reads that the directory also holds each peer's caches, which belong to that peer's subordinate id."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: lymnet/farmserve/serve_test.go#TestRun
    summary: "The range deletes tests that no Loosened-Check trailer names, such as TestHandoff, TestARevokedKeysHeldForwardKeepsItsPortsParked, TestAPairingThatRenamesTheFarmClosesTheHeldConnection and TestAForwardClaimedByOneHubNamesItToAnother"
    fix: "Restore no test. In the commit that carries this round's fixes, add one `Loosened-Check:` trailer for each deleted test function no trailer of the range names and no remaining test replaces. The candidates are TestPickListenAddress, TestNewFarmPairing, TestFarmCandidates, TestFarmForwardCommand, TestPruneFarmServersKeepsOnlyTheBuildsInUse, TestRunKeepsItsForwardSession, TestHandoff, TestALinksPairingIsTakenOnlyFromItsOwnPeerAndHub, TestAPairingThatRenamesTheFarmClosesTheHeldConnection, TestARevokedKeysHeldForwardKeepsItsPortsParked, TestAForwardClaimedByOneHubNamesItToAnother, TestBeginRefusesWhileTheFarmDrains, TestServerDialsTheNextCandidateAndFollowsAMovedListener and TestPeerLinkServesOnlyALinkedSendersHub. As the cause give what the branch shows, such as that a `git grep` of the function or word the test drove finds nothing. For one whose behaviour a remaining test still holds, name that test instead."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: handler
    location: lymnet/farmserve/units.go#noSwapSetting
    summary: "The D13 criterion that a laptop serves a run with its swap file on, and that the server's memory.swap.current then reads 0, has not been run; the landing summary lists it as not run and no test reads that value under a real systemd unit"
    fix: "Leave the code as it is. The run's parent chooses: have the operator serve one run on a laptop with swap on through the unit and record `/proc/swaps`, the server cgroup's `memory.swap.max` and its `memory.swap.current` afterwards, or accept the criterion as unproven until the first laptop deploy. A run's session may change no serve setting on a real machine, so neither this review nor the fixer can take the figure."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: cmd/lym/daemonwakeups_test.go:87
    summary: "The new keeper loop's file, lymnet/peerservice/farmkeep.go, is missing from unboundedWaitFiles, so the guard does not hold its waits to a second or more"
    fix: "Add `\"lymnet/peerservice/farmkeep.go\",` to `unboundedWaitFiles` beside `lymnet/peerservice/discovery.go` and `lymnet/peerservice/link.go`. The file holds no sub-second literal, so the guard stays green."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/link.go#takeFrame
    summary: "A link frame that newly says the peer farms does not wake the keeper, so the farm connection can wait up to the one-minute recheck"
    fix: "In the `farmwire.FramePeerLink` case of `takeFrame`, call `d.wakeFarms()` after `open.setLatest(theirs)`. The offer's own wake runs before this frame arrives, so it can still read the old `Farms`."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/units.go#Keep
    summary: "After a daemon-reload that failed, Keep finds the new text on disk and never reloads, so limitsSwap vouches for a limit the loaded unit lacks and a start with swap on reports success for a server that then refuses"
    fix: "Have `State` also ask `systemctl show` for `NeedDaemonReload`, carry it in `UnitState` as false when the value is absent, and have `Keep` run `daemon-reload` when the text differs or the unit needs a reload. Unverified: the systemd stand-in `farmkit.NewSystemd` was not read, so check how it answers `show` before relying on it, and the expected call lists of its tests may name the property list."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/peerservice/farmconn.go:27
    summary: "Every retry sends the pairing again, so a sender with about 24 hubs whose farm connections all fail passes the request bound within seconds, and the peer ends the whole link, mail and releases included"
    fix: "Raise `farmRequestBurst` to `5 * maxPeerPairings` and say in its comment that it holds the tries each hub makes while its wait doubles to the ceiling. The tries fall at about 0, 1, 3, 7 and 15 seconds, so 64 hubs send at most 320 before the waits reach 30 seconds, after which four a second covers them."
  - id: F10
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: lymnet/peerengine/setup.go:187
    summary: "The root setup script still serves the removed forward: its sshd drop-in sets `AllowTcpForwarding remote`, and it records a boot id that nothing reads any more"
    fix: "The run's parent chooses. Either keep both for now, since `restrict` on every key line already refuses a peer's forward, or remove them: set `AllowTcpForwarding no`, drop the `boot=` line and the `boot` value of the record (setup.go:373 and :379), drop `netdirs.BootIDFile`, update lymnet/peerengine/start_test.go:36, and raise `PeerSetupRevision`. Removing them has the operator run the root script again on each farm machine, and since the setting stands above the `Match` block it also stops the operator's own `ssh -R` through that sshd."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-sole-parsers.md:23
    summary: The sole-parser list calls it the farm server's stored pairing, but no pairing is stored any more
    fix: "Change the entry to `The pairing a farm connection opens with: lymnet/farmwire, through DecodePairing.`, keeping the backticks around the package and the function."
  - id: F12
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/testkit/farmstart/install.go:27
    summary: Two test-kit docstrings justify the short directory by the server's handoff socket, which no longer exists
    fix: "Delete the sentence `The directory's path is short, so the server's handoff socket in it stays within the system's limit.` here and in the docstring of `InstallFarm` in internal/testkit/lymbin/lymbin.go."
  - id: F13
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmcore/route.go:104
    summary: "Comments still say a farm peer is expected to dial, or speak of a dial wait, though the peer services now open the connections"
    fix: "Write `expected to connect` in lymnet/farmcore/route.go:104, internal/beamsetting/beamsetting.go:139 and internal/gatecli/farmchoice_test.go:1, and `costs it no wait` for `costs it no dial wait` in route.go:109."
---

The diff does what the board entry asks: D6 whole, its parts of D3 and D5, and D13 with its docs.
Nothing found blocks it.

## What was driven

Every run below was local, at tier 1 unless named, and ended with no failure.

- `TestFarmConnectionsCrossBothWaysOverOneLogin`, over a real sshd.
- All of `lymnet/peerservice`, `farmserve`, `farmlisten`, `farmcore`, `peerengine` and `farmwire`: 820 passed, one skipped.
- `internal/peercli`, `gateslot`, `lymdirs` and `hubview`.
- The farm, listener and pairing tests of `internal/gatecli`, and `TestPeerLinkFlows`.
  These include the four tests the landing summary lists as not run.
- The farm and joined-machine tests of `lymnet/peerservice` under the race detector, three times over.
- `TestDaemonWakeups` and `TestNetworkOwner`, at tier 0.

## Focus entries

1. **Connection lifecycle:** no blocked or leaked end found.
   A replaced or ended connection closes both its ends, and `endFarm` waits only on a relay that both closes free.
   Failed tries back off, and an asked peer is asked again after 30 seconds.
   F1, F7 and F9 are what remains.
2. **Admission:** not a defect.
   The farm server's socket takes only the peer service's user, the listener's socket has mode 0600, and a disabled hub is left out before anything is sent.
3. **Pairing and token lifetime:** not a defect.
   Pairings live in memory, go when the link drops, and are sent again with each try.
   A server start removes those an earlier build stored.
4. **D13 start paths:** they follow the record, and the refusals name its way forward.
   F8 is the one path where the unit on disk and the loaded one can differ.
5. **Acceptance criteria:** the flow test and the swap tests assert their criteria in tier 1.
   `docs/gate-farm.md` covers swap with and without the unit, and hibernation.
   F5 is the criterion nobody has run.
6. **Removed tests:** F4.
7. **Leftovers:** F2, F3, F10, F11, F12 and F13.
   The `PATTERN-gate-farm` line in `PATTERN.md` carries the declared text, and both config keys stay in the template.

### [MEDIUM] Two hubs of one origin share one farm connection

**Location:** lymnet/peerservice/farmkeep.go:120

**Issue:** The key is the peer and the origin.
`openFarms` starts a try for the first hub, and the second hub then meets that try's `opening`, its wait or the held connection, so it is passed over.
`sendingHub` takes the first match as well, and the far side holds one pairing per origin.
`cmd/lym/hubfacts.go` returns every farm-enabled hub without merging or refusing two of one origin.
If the first hub's listener is down, the second hub is starved too, although its listener runs.
The farm server itself tells the hubs apart by `<peer>/<hub>`.

### [MEDIUM] The wakeup rule's list describes deleted loops

**Location:** pattern/PATTERN-daemon-wakeups.md:188

**Issue:** The three files the entries name do not exist, and the two loops that replace them are not listed.
The rule itself is kept by the new code, so this is a stale list and not a violation.

### [MEDIUM] The file placement rule describes state nothing writes

**Location:** pattern/PATTERN-lym-files.md:148

**Issue:** `PeerForwardsDirName` occurs in no Go file, and `lymnet/farmserve/prune.go` removes the stored pairings that line 151 still places.

### [MEDIUM] Deleted tests without a Loosened-Check trailer

**Location:** lymnet/farmserve/serve_test.go#TestRun

**Issue:** The trailers cover tests that lost cases, but no commit message names the test functions deleted whole.
The answer key asks for the behaviour they checked to go, so the deletions are right and only the record of them is missing.

### [MEDIUM] The laptop criterion of D13 is unproven

**Location:** lymnet/farmserve/units.go#noSwapSetting

**Issue:** The tests start the server with a stand-in swaps file and cgroup directory.
No test shows that a real unit keeps the server's memory out of swap, which is what the criterion measures.

### [LOW] The keeper's file is outside the wakeup guard

**Location:** cmd/lym/daemonwakeups_test.go:87

**Issue:** The guard checks literals only in the files its list names, and the diff added `farmsocket.go` but not `farmkeep.go`.

### [LOW] A peer that begins to farm is noticed late

**Location:** lymnet/peerservice/link.go#takeFrame

**Issue:** `farmingLinks` reads `Farms` from the latest link frame, and storing that frame wakes nothing.
The peer's offer, which does wake the keeper, goes out before the link frame.

### [LOW] A failed reload is never repeated

**Location:** lymnet/farmserve/units.go#Keep

**Issue:** `Keep` reloads only when it wrote the file, and `limitsSwap` reads that file and not the loaded unit.
The pre-unit probe then leaves swap to a unit that has no limit, and `Start` returns before the server's own probe refuses.

### [LOW] Many failing hubs end their own link

**Location:** lymnet/peerservice/farmconn.go:27

**Issue:** The burst is one request per hub, while a hub sends one per try.
With 24 failing hubs, 96 requests fall within seven seconds, against 92 the bound admits.

### [LOW] The root setup script still serves the removed forward

**Location:** lymnet/peerengine/setup.go:187

**Issue:** The reverse forward was lym's only use of the sshd setting, and freeing parked ports was the only use of the recorded boot id.
No peer gains anything from either, and the landing summary names the setting.

### [LOW] The sole-parser list names a stored pairing

**Location:** pattern/PATTERN-sole-parsers.md:23

**Issue:** `DecodePairing` now reads the pairing that opens a connection on the farm server's socket.

### [NIT] Docstrings name the removed handoff socket

**Location:** lymnet/testkit/farmstart/install.go:27

**Issue:** The reason both docstrings give for a short path no longer exists.

### [NIT] Comments still say a farm dials

**Location:** lymnet/farmcore/route.go:104

**Issue:** The peer services open the connections, so no farm dials a listener.

## Rejected

- The code-scope lens's separate finding on the recorded boot id is merged into F10, since both changes need the same script revision.
- The question whether F2 breaks `PATTERN-daemon-wakeups` and so blocks: the rule bounds how often a wait wakes, and the new loops keep it.
- The code-correctness lens's open question on the context of `takeFarmRequest`: it is the service's context, handed on through `serveLink`, so a farm connection outlives a dropped link and ends with the service.
