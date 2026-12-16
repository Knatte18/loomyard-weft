---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    location: internal/gatecli/farmssh.go#farmHubRecords
    origin: handler
    summary: The farm setup script's hub check repeats the default state path `.local/state/lym` and the hubs record key `hub_path` as literals, apart from standalonestate's derivation and hubregistry's field tag (PATTERN-code-conventions, named constants).
    fix: "In internal/standalonestate declare named constants for the state base under the home directory (`.local/state`) and the lym directory name (`lym`), use them in `UserStateDir` (standalonestate.go:183-189), and build `farmHubRecords` from them. In internal/hubregistry declare an exported constant for the hub path key `hub_path`, add a tier0 test that reads the JSON tag of the `HubPath` field (hubregistry.go:44) by reflection and asserts it equals the constant, and fill the step-9 grep in `farmSetupScript` from that constant through a new placeholder that `renderFarmSetupScript` replaces. Unverified: whether other packages repeat the `.local/state` literal and should move onto the same constant."
  - id: F2
    severity: BLOCKING
    class: design
    location: internal/gatecli/farmssh.go#farmSetupScript
    origin: handler
    summary: The `lymfarm watch` window retries `wsl.exe ... lym farm watch` every 5 seconds with no back-off for as long as the window lives, an unbounded wait that never backs off while idle (PATTERN-daemon-wakeups).
    fix: "In step 9 of `farmSetupScript`, make the inner PowerShell loop back off: start the sleep at 5 seconds, double it after each non-zero exit up to 60 seconds, and reset it to 5 once `lym farm watch` has run. Add a bullet for this wait to the unbounded-wait list in pattern/PATTERN-daemon-wakeups.md naming internal/gatecli/farmssh.go, its 5-to-60-second back-off and that it spawns one wsl.exe per try. Unverified: whether `cmd/lym/daemonwakeups_test.go` scans string templates; if it does, list `internal/gatecli/farmssh.go` in `unboundedWaitFiles`."
  - id: F3
    severity: MEDIUM
    class: decision
    location: internal/farmserve/serve.go#serveStored
    origin: lens:code-scope
    summary: "Releases over every peer link both ways (D9) are built only for an own-user server: `followInstalled` starts only when `opts.OwnUser != nil`, so a deploy on a farm-user serving machine never reaches a machine that only sends runs to it."
    fix: "Leave the code in place and defer to the run's parent, who chooses one of two options. (a) Accept the gap: a farm-user server picks up a deployed release only when the peer setup script runs again or a caller pushes it. (b) Build the missing piece: a farm-user server follows the operator's verified release. This needs a release directory the farm user can read, which the code does not provide today, since `tools/deploy` and the operator's state directory do not reach /var/lib/lymfarm. The doc wording is a separate finding, F6."
  - id: F4
    severity: MEDIUM
    class: consistency
    location: _lym/landing/summary.md
    origin: handler
    summary: "The change description calls the door `two-way`, but the diff pushes releases outward: an own-user server now offers a deployed release to the senders it serves, and they install it. It also adds a record, `peer-runs.json`, that another binary reads (the operator's `lym` reads the farm user's server's record). A revert undoes neither."
    fix: "In the `## Merge danger` section of _lym/landing/summary.md, change the line `**Door:** two-way` to `**Door:** one-way`."
  - id: F5
    severity: LOW
    class: design
    location: internal/viewcli/farm.go#readFarm
    origin: lens:code-correctness
    summary: When the farm machines, the gate config or the task-setting chain fail to read, readFarm returns `hubview.FarmFacts{}` and drops the peers it already read. That contradicts its own doc comment and docs/hub-view.md, which say every hub's panel lists the peers.
    fix: "In `readFarm`, return `facts` (which holds `Peers` and `PeersCause`) in place of `hubview.FarmFacts{}` on each error return. In `farmPanel.Render` (internal/hubview/farm.go), set `page.Peers, page.PeersCause` from `facts` before the early return on the `ReadFarm` error, so the error page still lists the peers."
  - id: F6
    severity: LOW
    class: consistency
    location: docs/gate-farm.md#Releases over the peer links
    origin: lens:code-scope
    summary: "The new text \"A machine passes on a release it installed: its listeners and its farm server restart as the new `lym`\" is true only of an own-user server. A farm-user server never follows a release its machine installed."
    fix: "In docs/gate-farm.md, section `## Releases over the peer links`, reword the sentence to say that the listeners restart as the new `lym`, and that a farm server serving as the operator's own user does too, while a farm user's server takes a new `lym` only from a caller's push or the next run of the peer setup script."
  - id: F7
    severity: LOW
    class: design
    location: internal/farmserve/peers.go#callerNames
    origin: lens:code-correctness
    summary: A run of a pairing with no peer name (a hub farm paired without the peer policy, since `Pairing.Peer` is omitempty) shows a blank sending machine in `lym farm watch` and a ` · LYM` label in the gate-runs peer group. On such a farm the status-record warning sends the operator to a peer setup script that does not apply.
    fix: "In `scheduler.peerRuns` (internal/farmserve/peerruns.go), leave out of the record any holder whose `callerNames` peer is empty, since such a run is no peer's. In `keepPeerRuns`, write the record only when the server has a peer policy, or word the farm-user way forward so it covers a farm with no peer. Unverified: whether a farm-user server without a policy file still serves non-peer pairings in production; read `admit` in internal/farmserve/peers.go to confirm before choosing."
  - id: F8
    severity: LOW
    class: consistency
    location: internal/hubview/farm.go#farmPanel.Render
    origin: lens:code-affected-set
    summary: "The two-row tile is still described as \"the farm's state, the farm switch and one line per machine\" in the Render doc comment and in the `farm` row of docs/hub-view.md's panel table. templates/farm.html now renders a peer line in the compact tile too."
    fix: "In the `Render` doc comment of internal/hubview/farm.go and in the `farm` row of the panel table in docs/hub-view.md, add that a tile of two rows also shows one line per peer."
  - id: F9
    severity: NIT
    class: consistency
    location: pattern/PATTERN-sole-parsers.md
    origin: lens:code-affected-set
    summary: The new on-disk status record `peer-runs.json`, with its sole reader `farmserve.ReadPeerRuns`, is missing from the list of formats with a sole parser, where the other farm records are listed.
    fix: "Add a bullet to the formats list in pattern/PATTERN-sole-parsers.md naming the farm server's status record `peer-runs.json` (`lymdirs.FarmStatusRecordName`) and its sole parser `farmserve.ReadPeerRuns`."
---

### [BLOCKING] The hub check of the farm setup script repeats the state path and the record key as literals

**Location:** `internal/gatecli/farmssh.go#farmHubRecords`
**Issue:** `farmHubRecords` is `"/home/*/.local/state/lym/" + lymdirs.HubsDirName + "/" + hubregistry.RecordFileName`.
The `.local/state` base and the `lym` directory name repeat what `standalonestate.UserStateDir` derives from its own literals (standalonestate.go:183-189).
The step-9 grep for `hub_path` repeats the JSON tag of `hubregistry`'s `HubPath` field (hubregistry.go:44).
If either source is renamed, the script silently decides every machine is farm-only.
PATTERN-code-conventions requires a name or path that can go stale to be one named constant.

### [BLOCKING] The watch window retries without back-off

**Location:** `internal/gatecli/farmssh.go#farmSetupScript`
**Issue:** Step 9 starts `do { wsl.exe -u lymfarm -e … farm watch; …; if ($code -ne 0) { Start-Sleep 5 } } while ($code -ne 0)`.
This loop lives as long as the window, which on a farm-only machine may be for good.
Until the peer setup script has installed `lym`, or whenever `lym farm watch` fails, it spawns `wsl.exe` every 5 seconds and never backs off.
PATTERN-daemon-wakeups requires an unbounded wait to back off while idle, and the pattern's list does not name this wait.

### [MEDIUM] D9's both-ways releases miss the farm-user serving side

**Location:** `internal/farmserve/serve.go#serveStored`
**Issue:** `s.loops.Go(s.updates.followInstalled)` runs only under `opts.OwnUser != nil`.
A farm user's server at `/var/lib/lymfarm/lym` changes only through a caller's push or the peer setup script.
D9 says "a deploy on Neve reaches each machine linked to it, directly or through a peer that holds it".
A deploy on a farm-user machine therefore never reaches a peer that only sends runs there.
Closing the gap needs a channel the farm user can read, which the code does not have, so the parent decides.

### [MEDIUM] The change description calls a one-way change two-way

**Location:** `_lym/landing/summary.md`
**Issue:** The final-summary spec says the door is one-way for "a record or board format another binary reads" and for "anything pushed outward, such as a release".
The diff makes an own-user server offer a release its machine installed to every sender, where it installs.
It also adds `peer-runs.json`, which the operator's `lym` reads from the farm user's server.

### [LOW] The farm panel drops the peers on an error path

**Location:** `internal/viewcli/farm.go#readFarm`
**Issue:** Every error return after `readPeers` returns `hubview.FarmFacts{}`.
`Render` sets `page.Peers` only after its early return on a `ReadFarm` error.
A hub whose farm machines or gate config fail to read therefore shows no peers, though the new doc says every hub's panel lists them.

### [LOW] The docs claim a farm-user server passes on installed releases

**Location:** `docs/gate-farm.md#Releases over the peer links`
**Issue:** The section says a machine's "listeners and its farm server restart as the new `lym`", without limiting this to own-user mode, which is the only mode `followInstalled` covers.

### [LOW] Runs of a pairing with no peer name show a blank sending machine

**Location:** `internal/farmserve/peers.go#callerNames`
**Issue:** `pairingKey` is `pairing.Peer + "/" + pairing.Hub`, and `Peer` may be empty (farmwire/pairing.go:87-89).
For such a run, `callerNames` gives an empty peer, which both views show as a blank label.
On such a farm-user farm, the warning for the missing status directory sends the operator to the peer setup script.

### [LOW] The compact farm tile's description omits the peers

**Location:** `internal/hubview/farm.go#farmPanel.Render`
**Issue:** `farm.html` renders `<b>name</b> peer` in compact mode too, but neither the `Render` doc comment nor the hub-view.md table row says that the two-row tile shows peers.

### [NIT] The status record is missing from the sole-parsers list

**Location:** `pattern/PATTERN-sole-parsers.md`
**Issue:** `peer-runs.json` is a new on-disk format whose sole reader is `farmserve.ReadPeerRuns`, and the list of such formats does not name it.

## Rejected

- code-scope F1 (the watch window is opened by the farm setup script, not the peer setup script): D8 says "the setup script keeps a window open … beside the `lymfarm SSH` window", and the farm setup script is the one that owns that window. Programs in the distribution cannot open a Windows window, so this reading of the entry is the one D8 supports, not a deviation.
