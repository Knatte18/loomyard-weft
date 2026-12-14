---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D6
    summary: "D6's install condition fires whenever the plugin tree differs from the manifest's tar hash, yet step 2 skips a plugin not installed and the record defines no way to compare an unpacked cache tree with a tar hash, so a receiver can reinstall, rename lym and restart every long-lived lym process at every offer, without end"
    fix: "In D1 and D6 of decision-record.md, define the plugin check so it can settle: the manifest names a hash computed over a canonical listing of the plugin's tracked files (sorted relative path, mode and content hash of each, no mtime, uid or gid), and the receiver computes the same listing over the cache version directory. State in D6 that a plugin the receiver has not installed at the manifest's marketplace, name and version is left out of the install condition, and that a step whose target already hashes to the manifest's value is skipped, so a binary with matching bytes is never renamed again. Add to the lymrelease tier 0 criterion that a tree with a skipped plugin, and a tree mirrored once, both count as installed."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md#D5
    summary: "D5 and the root-cause constraint treat the start script as closed, but each hub's lym rewrites its own start-<hub> script on the farm at every start, including the gate calls' background start, so a hub still on a pre-change build keeps a script that fetches and installs its own unsigned build whenever no server holds the lock, such as after a farm reboot, and the farm alternates again"
    fix: "In D5 of decision-record.md, add the path a pre-change hub's start script takes (internal/gatecli/pair.go startScriptRun, rendered by the starting hub's own lym in internal/gatecli/farmssh.go renderFarmStartProgram) and close or bound it. Either have the new lymfarm, at its start, refuse to serve from a binary that is not the stored release's lymfarm while the install directory holds a release, and restore the release's lymfarm instead; or state in the migration constraint that the old start script can swap the farm until every paired machine has taken the hand step, and order the hand steps so every receiving machine is moved before Neve's first signed deploy. Name the chosen rule in the root-cause constraint too, so the premise that only two swap paths exist is stated with the third."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D4
    summary: "The farm offers a release only to a listener whose build differs, and the build id is the lymfarm hash, so an install that dies between D6's lymfarm rename and its lym rename, or a machine whose lym or plugin alone differs, is never offered again, which falsifies D6's recovery sentence; the farm also learns no caller build without an UpdateRequest, which a listener without a release no longer sends"
    fix: "In D4 of decision-record.md, replace the offer rule: the listener tells the farm, over farmwire, the serial of the verified release its machine holds, none when it holds none, and the farm offers its running release to every connected listener whose machine holds no verified release of that serial. State that this replaces the build-id test for offering, and that D6's install condition then decides whether anything is written. Add to the broad tier 1 criterion that a receiver whose lymfarm already matches but whose lym differs is offered the release and installs it."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D4
    summary: "restorePrevious and the start script's fallback both run lymfarm.previous, which after the old-frames migration or a start-script fetch is a non-release build, so the farm can serve a build that is no verified release, against the Scope's end to every such swap, and the record states no bound for it"
    fix: "In D4 and D5 of decision-record.md, state what lymfarm.previous holds once the farm holds a release: when the farm swaps to a release's lymfarm it keeps as previous only the lymfarm of an earlier verified release, and otherwise removes the previous binary, so restorePrevious (internal/farmserve/update.go) and the start script's fallback over server and previous (internal/gatecli/pair.go startScriptRun) can only bring back a release. State what the farm runs when the release's lymfarm fails and no earlier release is kept: it stays down for every hub with the cause in its down reason until a newer release arrives."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D4
    summary: "lym gate farm start --repin has no stated carrier, since the start reaches the farm only as an SSH program and pairing while the constraint lets the pin travel only over farmwire, no stated bound on which connection may set the new pin, and no stated effect on the farm's stored release, serials and refused records"
    fix: "In D4 of decision-record.md, state how --repin reaches the farm within the PATTERN-gate-farm constraint, for example: the start marks the hub's listener to send a repin frame over farmwire naming its machine's public key, and the farm replaces its pin only from that frame on a connection of a hub whose token it holds. State the bound this flag opens (any paired hub on a linked machine can repin, as it can already replace the server through its start script) and what a repin does to the stored state: the farm drops a stored release that does not verify against the new pin and clears its refused records, so it offers nothing until a release signed by the new key arrives. Add the repin to the broad tier 1 criterion."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md#D7
    summary: "D7 relies on a start that replaces a running listener once it records no active run, but startFarmListener starts nothing while a live listener matches the address, token and forward and never replaces one on a build change, so a deploy's start is a no-op and the release reaches the farm only at a later gate call; the record does not say the replacing start is new or how it treats active runs"
    fix: "In D7 of decision-record.md, state that the replacing start is new: a start that, for a live listener whose recorded binary identity differs from the installed lym, ends it through runproc when it records no active run and otherwise leaves it to drain and returns without waiting, then starts a listener on the new binary. Name that the deploy does not wait on active gate runs. Keep the tools/deploy tier 0 criterion and add that a live listener on the old binary with no active run is replaced."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 installs beside selfexec.LymBinary and selfexec.FarmBinary, which for a listener started from a dev build resolve to .dev-bin, and that listener holds no verified release while it trusts Neve's own key, so it installs the release over the dev build, against D5's line that such a hub's runs stay local and the Scope's line that dev builds are never sent"
    fix: "In D6 of decision-record.md, add that a listener installs only when its own binary is production-stamped (internal/buildinfo.Channel, which tools/deploy sets to production or dev), so a dev-stamped listener neither installs nor pushes and its down reason names the dev build. Correct D5's dev-build sentence to match."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D3
    summary: "lym machine release key creates a signing key on any machine, a machine holding a key trusts its own key without a pin and its production deploys sign, so a second signer can appear, win the farm's first-writer pin and lock out Neve's hubs; the record states neither which key a machine trusts when it holds both a key and a pin nor any bound on who may create a key"
    fix: "In D3 of decision-record.md, state that a machine holding a pin trusts only the pinned key, even when it also holds a release key, and that lym machine release key refuses on a machine that holds a pin of another key, naming lym machine release trust --clear as the way forward. State the remaining bound: a machine with neither a key nor a pin can still create a key and become a signer whose releases only machines that pin it accept."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md#D4
    summary: "A release whose lymfarm the farm refused is dropped and recorded by build, but the Hello names only the running and pending serials, so every linked listener holding it still sees a higher serial and pushes the whole release at every connection until a new deploy"
    fix: "In D4 of decision-record.md, add the refused serials to what the farm's Hello carries, and state that a listener pushes no release whose serial the farm names as refused; its down reason then names the refusal and its cause. Add to the broad tier 1 criterion that a refused release is not pushed again."
  - id: F10
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#Open risks
    summary: "The Open risks line leaves OSL46's platform for later although the board already records it as Linux: design-tenting-na-without-landlock names OSL46 as a machine whose kernel lacks Landlock ABI 9 (Linux older than 7.1), and its older distribution is the case D2's static link exists for"
    fix: "In decision-record.md, replace the OSL46 Open risks line with a fact in D2's rationale or the Constraints: OSL46 runs Linux with a kernel older than 7.1, per the board entry tenting-na-without-landlock; state its architecture as unverified from Neve only if the writer cannot read it from a record, and keep that one remaining unknown as the risk."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D2
    summary: "D2's evidence ran only --help and machine --help, which never reach the cgo tree-sitter parse that is the reason lym keeps cgo, and was taken on the builder's own glibc, so the claim that the static lym runs whatever the receiving machine's C library is not pinned by a result that reaches the changed path"
    fix: "In D2 of decision-record.md, record a run of the statically linked lym that parses a source file through quarry's tree-sitter grammars, naming the command and its output, and record that run inside a container or chroot of an older distribution's userland, naming the image; state which result was observed. Add to the tools/deploy tier 0 criterion, or to a Review criterion, how the static binary's tree-sitter parse is checked."
  - id: F12
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D1
    summary: "The serial stays above earlier ones only while the deploy machine's release directory survives; once it is lost with the clock behind, every receiver and the farm refuse the next release and the record gives no way forward"
    fix: "In D1 of decision-record.md, state the way forward for a lost release directory: a signed deploy reads the highest serial a connected farm's Hello names, through the listener's state record, and signs above it; with no farm reachable it refuses to sign and names that cause."
  - id: F13
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md#Acceptance criteria
    summary: "The tools/deploy package doc states that deploy is the only route by which lym and the loomyard plugins are installed and that each machine deploys on its own, which D6's listener install makes false, yet the Acceptance criteria name no doc statement for it"
    fix: "Add a Review line to the Acceptance criteria of decision-record.md: the package doc of tools/deploy states that a signed production deploy also writes a release that linked machines install through their farm listener, and no longer claims it is the only install route or that each machine deploys on its own."
  - id: F14
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md#Open risks
    summary: "The Open risks line asking the parent to confirm that dev work on Neve may lose the farm is settled by the board entry's own design, which says a machine on another build takes no work from, and sends none to, a machine on the deployed build until it has updated"
    fix: "Drop the dev-build line from Open risks in decision-record.md and the matching Open for the parent line from the support log's question ledger; D5 keeps its dev-build sentence, corrected per F7."
---

### [BLOCKING] The plugin-tree install condition can reinstall without end

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** D6 installs when any of `lym`, `lymfarm` or the plugin tree differs from the manifest, but its own step 2 skips a plugin that is not installed, as `syncPlugins` does (`tools/deploy/main.go:292-297`).
D1 pins a tar's SHA-256, and the record never says how an unpacked cache directory is compared with it: tar headers carry mtime, mode and entry order.
On such a receiver the condition holds at every offer.
Each install renames `lym` again, which gives a new file identity that every `selfexec` watcher acts on (`internal/selfexec/selfexec.go:114-132`), and the listener drains.
The next gate call starts a listener, the farm offers again, and the cycle repeats.
The bound-breaker, existing-paths and walkthrough lenses and the handler each found this.

### [BLOCKING] A pre-change hub's start script still swaps the farm

**Location:** `_lym/discussion/decision-record.md#D5`

**Issue:** The start script on the farm is per hub, `start-<hub>`, and each start rewrites it from the starting hub's own `lym` (`internal/gatecli/farmssh.go:312-316`, `internal/gatecli/pair.go:822-843`).
That includes the gate calls' background start while no farm is connected (`docs/gate-farm.md:87-88`).
A hub still on a build from before this change keeps today's `startScriptRun`, which fetches and installs its own build whenever the installed one differs and no server holds the lock (`internal/gatecli/pair.go:735-745`).
After a farm reboot that hub can win the start, so the alternation the Goal names returns until every paired machine has moved.
D5's refusal covers update frames only, and the old script fetches over bootstrap.
The record neither closes nor bounds this, and its premise that the update and the new start script are the only swap paths does not hold.
All four lenses found it.

### [BLOCKING] Offering on a differing build id leaves a partial install unrepaired

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** The farm offers its release to a listener "whose build differs", and the build id is the `lymfarm` hash (`internal/farmwire/messages.go:52`).
D6 renames `lymfarm` at step 3 and `lym` at step 5.
A death between them leaves the receiver's `lymfarm` equal to the farm's build, so no offer comes again, and D6's sentence that the next offer installs again is false.
A machine whose `lym` or plugin alone differs is never offered either.
The farm also learns a caller's build only from an `UpdateRequest` (`internal/farmserve/connection.go:148-174`), which under D5 a listener without a release no longer sends.
The interactions and walkthrough lenses found it.

### [MEDIUM] The rollback and the start script's fallback run a non-release previous binary

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** `restorePrevious` (`internal/farmserve/update.go:482-495`) and the start script's loop over `$server` and `$previous` (`internal/gatecli/pair.go:756-760`) both run `lymfarm.previous`.
After the old-frames migration that file is the pre-change build, which takes unsigned update frames and knows no pin.
The Scope promises an end to every swap to a build that is no verified release, and the record is silent on this path.
The bound-breaker, existing-paths and walkthrough lenses found it.

### [MEDIUM] `--repin` has no carrier, bound or effect on the stored state

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** `lym gate farm start` reaches the farm only as an SSH start program with the pairing on stdin (`internal/gatecli/farmssh.go:480-486`), and the pairing has no key field (`farmssh.go:321-330`).
The record's `PATTERN-gate-farm` constraint lets the pin travel only over `farmwire`.
The record says neither how the new key arrives nor which connection may set it.
It also leaves open what happens to a stored release signed by the old key, and to the farm's serials and refused records.
The rubric's attack-surface question applies to this new flag.
All four lenses and the handler found it.

### [MEDIUM] D7's replacing start does not exist

**Location:** `_lym/discussion/decision-record.md#D7`

**Issue:** `startFarmListener` returns without starting anything while a live listener matches the address, token and forward (`internal/gatecli/pair.go:543-551`).
It ends a listener only on a changed setting, and then waits in `awaitListenerDrain` while runs are active.
Right after a deploy, the old listener has not yet seen its binary change twice, so the deploy's start is a no-op.
The support log's item "walkthrough 2 … fixed" rests on a start the record never defines as new.
The walkthrough and existing-paths lenses found it.

### [MEDIUM] A dev-build listener installs the release over `.dev-bin`

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** `selfexec.LymBinary` and `selfexec.FarmBinary` resolve from `os.Executable` (`internal/selfexec/binary.go:20-68`), so a listener started from `.dev-bin` hashes and installs there.
It holds no verified release and trusts Neve's own key, so it installs the release over the dev build.
That contradicts D5's dev-build sentence and the Scope's "never sent".
The interactions, walkthrough and existing-paths lenses found it.

### [MEDIUM] Any machine can become a second signer

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** `lym machine release key` has no guard beyond the tent refusal, and a key-holding machine trusts its own key without a pin.
A key created on OSL46 by mistake makes it a signer whose time-based serials compete with Neve's.
Its listener can then win a fresh farm's first-writer pin.
The record does not say which key wins when a machine holds both a key and a pin.
The bound-breaker lens found it.

### [MEDIUM] A refused release is pushed again at every connection

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** The farm records a refused release by build (`internal/farmserve/update.go:389-397`), but the Hello names only the running and pending serials.
Every linked listener holding the refused release still sees a higher serial and pushes both binaries and the plugin tar at each connection, until a new deploy.
The interactions lens found it.

### [MEDIUM] OSL46's platform is researchable and already recorded

**Location:** `_lym/discussion/decision-record.md#Open risks`

**Issue:** The board entry `tenting-na-without-landlock` (`_bolt/design-tenting-na-without-landlock.md:9`) names OSL46 as a machine whose kernel lacks Landlock ABI 9 (Linux older than 7.1).
The record instead leaves the platform as a risk to find out later, which is the rubric's deferred research question.
The handler found it.

### [MEDIUM] D2's evidence does not reach the cgo path

**Location:** `_lym/discussion/decision-record.md#D2`

**Issue:** The recorded run executed `--help` and `machine --help` on Neve's own glibc 2.43.
Neither command runs quarry's tree-sitter parse, the one reason `lym` keeps cgo.
No production package imports `os/user`, so `osusergo` changes nothing reachable, and the open fact is the static cgo path on another userland.
The rubric's unpinned-tool-fact and measurement bullets apply.
The bound-breaker lens and the handler found it.

### [LOW] A lost release directory leaves no way forward for the serial

**Location:** `_lym/discussion/decision-record.md#D1`

**Issue:** The serial is the larger of the deploy time and the last serial plus one.
With Neve's release directory lost and its clock behind, the next serial falls below what the farm and the receivers hold, and both refuse it.
The support log rejects a counter for this same loss.
The bound-breaker lens found it.

### [LOW] The `tools/deploy` package doc becomes false and no criterion names it

**Location:** `_lym/discussion/decision-record.md#Acceptance criteria`

**Issue:** `tools/deploy/main.go:1-13` states that deploy is the only route by which lym and the plugins are installed, and that each machine deploys on its own.
D6 makes both statements false, yet the Acceptance criteria name only `docs/gate-farm.md`, the glossaries and the new package doc.
The handler found it.

### [LOW] The dev-build open risk is settled by the board entry

**Location:** `_lym/discussion/decision-record.md#Open risks`

**Issue:** The board entry's Design says a machine on another build takes no work from, and sends none to, a machine on the deployed build until it has updated.
That already answers whether a dev build on Neve may lose the farm, so it is no question for the parent.
The handler found it.
