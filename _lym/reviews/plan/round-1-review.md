---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: decision
    origin: handler
    location: _lym/plan/08-loom-broker-runner.md#loomCLI.runBrokered
    summary: "The `loom-resume` relaunch kind can never serve its real target. A parked driver is a live strand whose record holds a binding, so card 6's Decide refuses it, and card 8's replay-then-type path needs a held driver, which a parked driver never is."
    fix: "Two choices for the parent, since D3 defines `loom-resume` as the resume of a parked driver (a live pane, per `resumeParkedDriver`'s doc at internal/loomcli/driverresume.go and the `driverLive` check at internal/loomcli/resume.go:115-153) and also targets every relaunch at a record holding no binding. (a) Exempt `loom-resume` from the no-binding rule. Card 6's Decide then admits a `loom-resume` whose target is the run's driver strand and whose record binds a live pane with the matching pid. Card 8 drops the `ReplayHeldStrand` step and runs `lym loom resume`'s own checks (driver live, park marker present, no unfinished merge) before `resumeParkedDriver` types loom's composed line through shuttle's guarded send. The overview's Shared Decision `Every relaunch kind targets a held or unbound strand` and card 6's TestDecide row are rewritten to match. (b) Drop `loom-resume` from the closed set, with an `Added after Discussion` entry recording it; cards 6 and 8 and the overview lose the kind."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: handler
    location: _lym/plan/04-creel-broker-verbs.md#daemon.serveBroker
    summary: "serveBroker places the sender through `resolveSender` over `Delivery.Strands()`, which reads every worktree's reed.json and fails the whole listing on one unreadable state file. A tent that corrupts its own reed.json therefore blocks every broker request in the hub, its orch's `end` included, against D2 (reed.json is never read for placement) and D3 (a task editing reed.json cannot block its orch's end)."
    fix: "In card 4's Intent, serveBroker reads the peer with `readPeer`, refuses another hub's area through `refuseOtherArea`, polls `gone`, and never calls `Delivery.Strands` or `resolveSender`. BrokerPeer carries the request's program claim checked by `checkProgramClaim` (internal/creelengine/identity.go) in place of a resolved Sender, so card 6's Decide refuses a request that carries any program claim. Response.Sender is left empty for a broker verb. Card 6's `Facts.Program` text is changed to read the claim. Evidence: internal/creelengine/server.go:304-326 (`resolve`), internal/creelengine/identity.go:152-160 (`paneOfPeer` returns unreadable on strandsErr), internal/creelcli/delivery.go:227-236 (a state read failure fails the call)."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/plan/08-loom-broker-runner.md#loomCLI.runBrokered
    summary: "The `loom-driver` and `loom-resume` kinds run `startLLMDriverArm` and `resumeParkedDriver` on a CLI that nothing arms, since card 8 skips the verb's pre-run and arms only for `loom-step`. The card also omits the bootstrap lock and the driver strand action that D5 names (a dead driver strand removed under the bootstrap lock)."
    fix: "In card 8's Intent, `loom-driver` (and `loom-resume`, if F1 keeps it) arms the CLI for the target run through `c.arm` with the target anchor and the verb loom's own start or resume arms (`start` or `resume`). That sets `c.cfg`, `c.registry`, `c.driverPaneProbe`, `c.driverStarter`, `c.driverSender`, `c.location`, `c.runID` and `c.runDeps`, which `startLLMDriverArm` (internal/loomcli/start.go:82-120) and `resumeParkedDriver` read. For `loom-driver`, the runner takes the run's bootstrap lock, reads the driver strand action through `c.driverPaneProbe.Strands()` and `resolveDriverStrandAction` as `runDriverSpawnAndWait` does (internal/loomcli/start.go:328-345), refuses a live driver as a join, and passes the action and GUID to `startLLMDriverArm`. An arm that fails records its refusal, as the `loom-step` line already says."
  - id: F4
    severity: BLOCKING
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/01-reed-record-bound-panes.md#Engine.Resume
    summary: "Card 1 adds the restore call, its Info log and its save to `Engine.Resume` in internal/reedengine/lifecycle.go. The file is 1278 lines and listed in the PATTERN-file-length ratchet at 1278, so it may only shrink, and the card states no offsetting cut."
    fix: "In card 1's Intent, the restore, its log and the save hand-off live in one helper in internal/reedengine/identity.go that `Resume` calls on one line. The card names an existing span of lifecycle.go that moves out with it, such as a block of `Resume` or a helper only it calls, so lifecycle.go's net change is zero or negative. When the file shrinks, the card lowers its entry in cmd/lym/filelength_test.go:51. Evidence: `wc -l` gives 1278, and `Engine.Resume` is at lifecycle.go:775."
  - id: F5
    severity: BLOCKING
    class: consistency
    origin: handler
    location: _lym/plan/10-dobby-creel-restart.md#TestEnsureCreelWhileTenting
    summary: "TestEnsureCreelWhileTenting hands a switch value in place of shuttle's config and a counting start in place of creelcli's daemon start. Both stand in for repository modules, which PATTERN-test-stand-ins forbids. The dobby tick's existing tests that drive a real hub are tier1, such as TestHubDobbyDeps_PrimeTickEnsuresRelay."
    fix: "Card 10 drops the Create of `plan:internal/beamcli#TestEnsureCreelWhileTenting` and the Uses of `TestRestartHubPushers`. `ensureCreelWhileTenting` takes `prime *lymcwd.Location` and reads `shuttle.tenting` itself. Card 10 edits `internal/beamcli#TestHubDobbyDeps_PrimeTickEnsuresRelay` (tier1, internal/beamcli/dobbydeps_integration_test.go:378) to gain assertions. With `shuttle.tenting` set on through `configengine.Set` and no creel daemon, the prime's tick returns the error of creel's spawn under go test (internal/creelcli/spawn.go:62-63); with a daemon the test starts in process through `startCreelDaemon` (dobbydeps_integration_test.go:523), the tick returns no creel error. Unverified: whether the tick's joined error lets the test match the spawn error without a substring check; if it does not, creelcli gives that error a sentinel. The overview's tier0 budget line drops card 10's 0.1 s. Checked with `lym loom validate-plan --overlay`: no new blocking finding."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/03-shuttle-broker-entries.md#Runner.RequireTenter
    summary: "Card 3 claims the required-tenter guard holds for a gated kind's starts, but card 8 sets `RequireTenter`, `RevivalWrapRequiringTenter` and `TakePanesFromRecords` only on its own runner and engine. The gated kinds run on the runners their own wiring builds: webstercli's `c.runner` and `c.masterStarter` (internal/webstercli/run.go:23-35), and loom's armed stack (internal/loomcli/wiring.go:1427)."
    fix: "Choose one, and state it in cards 3 and 8. (a) Narrow the claim. Card 3's Intent says the guard holds for the ungated start, the account relaunch and a replay. For a gated kind it rests on card 8's pre-check that `tenting.Look()` answers a path, which on Linux fails only when /proc/self/exe cannot be read (internal/selfexec/binary.go:48-68). Card 8's Bound states that a gated kind's own runner keeps today's warn-and-go and reed.json kills inside the target worktree's session. (b) Reach the gated runners. Card 5's `RunDeps` and loom's wiring take an option that calls `RequireTenter` on the runner they build and `TakePanesFromRecords` and `SetRevival(RevivalWrapRequiringTenter(...))` on its reed engine, and card 8 passes it."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/08-loom-broker-runner.md#loomCLI.runBrokered
    summary: "The `webster` kind runs only `websterengine.Run`. `lym webster run` also commits the run's records through `fabricSync` after the run (internal/webstercli/run.go:107-125), so a brokered webster run leaves its records uncommitted, unlike the same code in a fresh process, which D5 requires."
    fix: "Card 5 exports the whole of `run`'s body, `websterengine.Run` followed by the fabric sync with `run`'s commit message, as one function (for example `RunAndSync(location) (websterengine.RunResult, error)`). Card 8's `webster` line calls it and records a sync failure in the result's error with `fabricSyncWayForward`. If the parent rules that a brokered webster run must not commit, card 8's Intent says so instead."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/06-strandbroker-rules.md#Request
    summary: "D3 lets an orch end every strand of a run it parents, removing the run's tmux session. Card 7 carries it out, but card 6's Request has no form for it and Decide states no rule for it, against the overview's `Pure core, thin shell` decision that every rule is Decide's. Card 7's end also omits the `internal/runproc` step D3 names."
    fix: "Card 6's Request gains a run-wide end form, for example `Target` naming a worktree with `All: true`. Decide admits it only for an orch caller whose own worktree is the target's `Parent`, refuses it from a task strand, and its Action lists every strand of the target worktree. TestDecide gains one row for each (served and refused). Card 7's `end` names the runproc call that ends the run's registered processes as teardown does, and names which teardown function it follows."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/plan/02-reed-record-pane-ops.md#Engine.ReplayHeldStrand
    summary: "ReplayHeldStrand refuses every strand that is not held. Card 6's Decide admits a `replay` of any record holding no binding, including the common unbound case where the pane died or the server was reborn (Held false), so the runner refuses with the host shell as the only way forward a relaunch D3 names (the held or unbound strand)."
    fix: "Card 2's ReplayHeldStrand relaunches a strand that is held, or that holds no live record binding on this engine's server. It refuses only an unknown strand and one whose record binds a live pane with the matching pid. It runs in record-pane mode, so the replaced pane is empty. Its name and card 8's refusal text change to match, for example to `ReplayStrand`. If the parent keeps the Held rule instead, card 6's Decide refuses a `replay` of a target the runner cannot serve, and the overview states that unbound non-held strands are relaunched only by reed's resume."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/06-strandbroker-rules.md#Place
    summary: "Place refuses when a record's binding names the caller's pane id with a different pid, and when more than one record binds the pane. After a server rebirth, other worktrees' records keep stale bindings until their own engine's next op (internal/reedengine/identity.go:190-197), and reborn pane ids repeat, so a stale record refuses a caller whose own record matches."
    fix: "Card 6's Place keeps only the records on socket whose binding names both the caller's pane id and its live pid. It answers the one such record, and refuses none or more than one. A record whose pane matches but whose pid differs is ignored, not refused. Card 6's Place rows change to match: a stale same-pane record beside a matching one is served."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/02-reed-record-pane-ops.md#Engine.recordPaneLocked
    summary: "Record-pane mode leaves two kill sites reading reed.json's pane ids, against the overview's claim that every kill on such an engine comes from the identity record. They are `reclaimDeadNameLocked` (internal/reedengine/strand.go:297-301), which the runner's ungated start reaches through the add, and `ReplaceStrand` (internal/reedengine/replace.go:62-69)."
    fix: "Card 2 adds `internal/reedengine#Engine.reclaimDeadNameLocked` and `internal/reedengine#Engine.ReplaceStrand` to its Edit targets. In record-pane mode each hands `killStrandPanes` the removed strands' `recordPaneLocked` answers, as `RemoveStrand` does. Card 2's ImpactSummary names them. Unverified: whether any broker path reaches ReplaceStrand; if none does, card 2 names it in the Shared Decision as outside the mode instead of editing it."
  - id: F12
    severity: MEDIUM
    class: scope
    origin: handler
    location: _lym/plan/06-strandbroker-rules.md#Decide
    summary: "Decide refuses an `end` whose target record holds no binding. D3's end removes the strand as teardown does and only limits which pane it kills, so the refusal goes beyond what the record licenses. It also leaves a held strand, such as one left by a failed account relaunch, unremovable from inside a tent."
    fix: "Card 6's Decide serves an `end` of an unbound target with an empty binding in the Action. Card 7's end then removes the strand on an engine set by `TakePanesFromRecords`, which kills no pane, and drops the `lym reed remove` way forward from this case."
  - id: F13
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/08-loom-broker-runner.md#TestBrokerRunCmd_RecordsAKindsRefusal
    summary: "Card 8 plans one tier0 and one tier1 test and names no file for either. PATTERN-test-speed requires the functions of one test file to name one tier (pattern/PATTERN-test-speed.md:25), so placing both in one new file fails the tier check."
    fix: "Card 8's Intent names two files: the tier0 test in internal/loomcli/brokerrun_test.go, and the tier1 test in internal/loomcli/brokerrun_integration_test.go, as bootstrapheal_integration_test.go already holds a newWiredPairFixture test on its own."
  - id: F14
    severity: LOW
    class: decision
    origin: handler
    location: _lym/plan/00-overview.md
    summary: "Two Shared Decisions depart from the decision record's text, each grounded in the code: records filed per anchor rather than per socket key (D2), and the no-tenter way forward naming the lym binary rather than a tenter install on PATH (D3). Neither is recorded in the decision record."
    fix: "The parent records an `Added after Discussion` entry for each departure in _lym/discussion/decision-record.md. One says the identity records lie per anchor under `lymdirs.ReedIdentityDirName` and the scan filters by `Socket` (internal/reedengine/identity.go:62-72). The other says `tenting.Look()` answers the running lym binary (internal/tenting/tenting.go:299-317), so the refusal names that binary's path. The plan needs no change."
  - id: F15
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/06-strandbroker-rules.md#Decide
    summary: "The no-tenter refusals of cards 3, 6 and 8 name a host off Linux as one cause. Decide's off-Linux refusal comes first, and the daemon and the runner share one host, so that cause never reaches the refusal; on Linux the refusal fires only when /proc/self/exe cannot be read."
    fix: "Cards 3, 6 and 8 drop the off-Linux cause from the no-tenter way forward and name the running lym binary's path not resolving, with a restart of creel's daemon from a host shell or turning `shuttle.tenting` off."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/01-reed-record-bound-panes.md#restoreRecordBindings
    summary: "Card 1 claims that no other strand's launch replaces a live record-bound pane, but a default-mode `RelaunchStrand` still takes `previousPaneID` from reed.json and kills it (internal/reedengine/spawn.go:96-103, hold.go:117). A tent that writes another live strand's pane into a held strand ahead of it in reed.json gets that pane killed on a host-side relaunch."
    fix: "Card 1's Intent narrows the claim to the paths it guards (Resume, the IfAbsent add and the dead-name reclaim), and states that a default-mode relaunch's replaced-pane kill stays within the target worktree's session, as D3's bound accepts."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/10-dobby-creel-restart.md
    summary: "Card 10 adds a creel restart to the prime dobby's tick, but the docs/overview.md beamcli line still lists only the hibernate request and the Slack relay (docs/overview.md:306), and no card extends it."
    fix: "Card 10 adds `docs/overview.md` under Extends and its Intent has the beamcli line name the creel daemon restart while `shuttle.tenting` is on. Checked with `lym loom validate-plan --overlay` together with F5: no new blocking finding."
  - id: F18
    severity: LOW
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/02-reed-record-pane-ops.md
    summary: "Cards 1 and 2 add code to internal/reedengine/strand.go (AddStrandUnless, reclaimDeadNameLocked, RemoveStrand), which is 949 lines against the 1000-line cap, and neither card gives a line budget or names where its new code goes."
    fix: "Cards 1 and 2 state that their new helpers (`restoreRecordBindings`, `recordPaneLocked` and the record-pane branch's list) live in internal/reedengine/identity.go, and that each edit in strand.go is a call of at most a few lines."
  - id: F19
    severity: LOW
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/10-dobby-creel-restart.md#ensureCreelWhileTenting
    summary: "Card 10 names no file for the new helper. Its neighbour `ensureSlackRelay` lies in internal/beamcli/dobbydeps.go, which the file-length ratchet lists at 1328 (cmd/lym/filelength_test.go:31), so placing the helper there would break PATTERN-file-length."
    fix: "Card 10's Intent places `ensureCreelWhileTenting` in internal/beamcli/dobbyprime.go, beside `primeTick`."
  - id: F20
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/07-strandbroker-handler.md#Handler.facts
    summary: "The broker run directory is per user, `<state>/broker-runs/<id>`, with no hub in the path, and card 7's facts reads every run under it. Every hub's daemon on the machine then lists, and may join by target name, runs other hubs started."
    fix: "Card 6's RunRequest records the hub path, and card 7's facts keeps only the runs whose request names this daemon's hub."
---

### [BLOCKING] `loom-resume` cannot serve a parked driver

**Location:** _lym/plan/08-loom-broker-runner.md#loomCLI.runBrokered

**Issue:** `resumeParkedDriver` resumes "the live, parked driver strand", and `lym loom resume` reaches it only with `driverLive` true (internal/loomcli/resume.go:115-153).
A live driver's identity record holds a binding, so card 6's Decide refuses its `loom-resume` (every relaunch must target a record with no binding).
Card 8 instead replays a held driver through `ReplayHeldStrand` and then types into the new pane.
But the only path that sets Held is `stopForRelaunch` (internal/shuttleengine/stop.go:147), and a parked driver is never held, so `ReplayHeldStrand` refuses it.
The decision record defines `loom-resume` both as the resume of a live parked driver and as a relaunch of an unbound strand, so the parent must choose.

### [BLOCKING] The broker's sender placement reads every worktree's reed.json

**Location:** _lym/plan/04-creel-broker-verbs.md#daemon.serveBroker

**Issue:** Card 4's serveBroker resolves the sender "through the same `resolveSender` call".
That call takes its strand listing from `Delivery.Strands()`, which reads every worktree's reed.json and fails the whole call when one state file cannot be read with its directory present (internal/creelcli/delivery.go:227-236).
`paneOfPeer` then answers the listing as unreadable, and `resolveSender` refuses.
It also refuses when `LYM_STRAND_NAME` disagrees with the reed.json pane name.
So a tent that writes a malformed reed.json in its own worktree blocks every broker request in the hub.
That breaks D2, which says reed.json is never read for placement, and D3, which says a task that edits reed.json cannot block its orch's `end`.

### [BLOCKING] `loom-driver` and `loom-resume` run on an unarmed CLI, outside the bootstrap lock

**Location:** _lym/plan/08-loom-broker-runner.md#loomCLI.runBrokered

**Issue:** Card 8 skips the verb's pre-run, which normally arms the CLI, and arms only for `loom-step`.
`startLLMDriverArm` reads `c.cfg`, `c.registry`, `c.driverPaneProbe`, `c.driverStarter` and `c.runDeps`, and takes the driver strand action and GUID as arguments.
`resumeParkedDriver` reads `c.location`, `c.runID` and `c.driverSender`.
D5 says the `loom-driver` start "removes a dead driver strand under the bootstrap lock", but card 8 names neither the lock nor where the action comes from.

### [BLOCKING] Card 1 grows a ratcheted file

**Location:** _lym/plan/01-reed-record-bound-panes.md#Engine.Resume

**Issue:** internal/reedengine/lifecycle.go is listed at 1278 lines in cmd/lym/filelength_test.go:51 and is 1278 lines now.
Card 1 adds the restore step, its log and the save to `Resume` there with no offsetting cut, which breaks PATTERN-file-length.

### [BLOCKING] Card 10's test stands in for shuttle's config and creel's start

**Location:** _lym/plan/10-dobby-creel-restart.md#TestEnsureCreelWhileTenting

**Issue:** The planned tier0 test passes a closure that answers the switch in place of shuttle's config, and a counting start in place of `creelcli.StartHubDaemon`.
Production fills both from other repository modules, so both are stand-ins that PATTERN-test-stand-ins forbids.
Following `TestRestartHubPushers`'s precedent does not exempt them.
The dobby's existing hub-driving tests, such as `TestHubDobbyDeps_PrimeTickEnsuresRelay`, are tier1, and so is the lowest tier where the acceptance criterion can be held without stand-ins.

### [MEDIUM] The required-tenter guard and record-pane mode miss the gated kinds' runners

**Location:** _lym/plan/03-shuttle-broker-entries.md#Runner.RequireTenter

**Issue:** Card 3 says the host runner's calls make the guard hold "for an ungated start, a gated kind's starts, the account relaunch and a replay".
But webster's and loom's kinds build their own runners and reed engines in webstercli's and loomcli's wiring, and card 8 changes neither.

### [MEDIUM] A brokered webster run skips webster run's fabric sync

**Location:** _lym/plan/08-loom-broker-runner.md#loomCLI.runBrokered

**Issue:** `lym webster run` calls `fabricSync` after `websterengine.Run` (internal/webstercli/run.go:107-125).
Card 5 exports only the deps, and card 8's `webster` line runs only `websterengine.Run`.

### [MEDIUM] The orch's run-wide end has no rule in the core

**Location:** _lym/plan/06-strandbroker-rules.md#Request

**Issue:** D3 lets an orch end every strand of a run it parents.
Card 7's end does this, but card 6's `Request` cannot express it and `Decide` neither admits nor refuses it, so the rule lives in the shell alone.
D3 also names `internal/runproc` for `end`, which card 7 does not mention.

### [MEDIUM] `ReplayHeldStrand` refuses the unbound strands Decide admits

**Location:** _lym/plan/02-reed-record-pane-ops.md#Engine.ReplayHeldStrand

**Issue:** A strand's record loses its binding when its pane dies or the server is reborn, with Held left false (internal/reedengine/reconcile.go:274-283, identity.go:190-197).
Decide serves a `replay` of such a strand, and the runner then records `ReplayHeldStrand`'s not-held refusal, whose only way forward is the host shell.

### [MEDIUM] Place refuses a placed caller over a stale record

**Location:** _lym/plan/06-strandbroker-rules.md#Place

**Issue:** After a rebirth, another worktree's record keeps its old binding until that worktree's engine runs an op, while pane ids repeat on the reborn server.
Card 6 refuses on any record whose pane matches with a different pid, and on two records binding one pane, so such a record refuses a caller whose own record matches.

### [MEDIUM] Record-pane mode leaves two kill sites on reed.json

**Location:** _lym/plan/02-reed-record-pane-ops.md#Engine.recordPaneLocked

**Issue:** `reclaimDeadNameLocked` and `ReplaceStrand` each hand `killStrandPanes` the pane ids `removeStrandLocked` reads from reed.json.
The reclaim runs on the runner's ungated start, inside the add.

### [MEDIUM] The refusal of an end of an unbound strand is not licensed

**Location:** _lym/plan/06-strandbroker-rules.md#Decide

**Issue:** D3 limits an `end` to the record's pane, but nothing in it refuses an end that has no pane to kill.
Card 6's refusal sends a tented caller to the host shell to remove a strand it may otherwise end.

### [MEDIUM] Card 8's two tests need two files

**Location:** _lym/plan/08-loom-broker-runner.md#TestBrokerRunCmd_RecordsAKindsRefusal

**Issue:** The card plans tests of two tiers with no file named, and one file may name only one tier.

### [LOW] Two departures from the decision record are not recorded in it

**Location:** _lym/plan/00-overview.md

**Issue:** The overview's `Identity records as landed` and `No tenter found` decisions correct D2's and D3's text from the code.
The decision record still states the original text.

### [LOW] The no-tenter way forward names a cause that never reaches it

**Location:** _lym/plan/06-strandbroker-rules.md#Decide

**Issue:** Decide refuses off Linux before the no-tenter check, so naming a host off Linux as that refusal's cause misleads.

### [LOW] Card 1 overclaims which launches spare a record-bound pane

**Location:** _lym/plan/01-reed-record-bound-panes.md#restoreRecordBindings

**Issue:** The restore runs only in Resume and on the add path.
A default-mode `RelaunchStrand` still kills reed.json's previous pane id.

### [LOW] The overview's beamcli line misses the creel restart

**Location:** _lym/plan/10-dobby-creel-restart.md

**Issue:** docs/overview.md:306 lists the prime dobby's restarts, and card 10 adds one without extending it.

### [LOW] strand.go has 51 lines of headroom and two cards grow it

**Location:** _lym/plan/02-reed-record-pane-ops.md

**Issue:** Neither card says where its new reed code goes, so together they can push strand.go past the 1000-line cap.

### [LOW] Card 10's helper has no file, and its neighbour's file is ratcheted

**Location:** _lym/plan/10-dobby-creel-restart.md#ensureCreelWhileTenting

**Issue:** internal/beamcli/dobbydeps.go is listed at 1328 lines and may only shrink.

### [LOW] Broker runs of every hub share one directory

**Location:** _lym/plan/07-strandbroker-handler.md#Handler.facts

**Issue:** `RunDir` has no hub in its path, and card 7's facts reads every run in that directory, so one hub's daemon reads another hub's runs.

## Focus settlements

- Cards 6 and 8 relaunch kinds: settled as F1 and F9; `replay` and `account` reach a held strand, `loom-resume` does not.
- Card 2's kill paths: `EndStrandProcess`, `RemoveStrand` and `launchStrandLocked` take the record's pane in the mode as claimed; two other kill sites do not (F11). The planned subtest reaches the `RemoveStrand` and `EndStrandProcess` branches and `recordPaneLocked`, not `launchStrandLocked`'s branch, which is no finding under the rubric.
- Fidelity: D2–D5, D8, D9 and the constraints are carried, with the gaps F1, F2, F7, F8 and F14; the Pattern-Departure trailer is on cards 6 and 7, and the keep-warm constraint belongs to the later part's waits.
- TestDecide: one table reaches every refusal the acceptance criterion names; the orch start in a worktree it parents is reachable, since only an ungated start there is refused. The Place rows change under F10.
- Card 8's tests: the tier0 order claim matches runBrokered as written, and the stand-in tenter is reachable, since `tenting.Look` reads PATH under go test (internal/tenting/tenting.go:303-309); the file split is F13.
- Card order and After edges hold: every `plan:` glyph a card uses is created by an earlier card that its Uses names.
- Attack-surface statements are present on cards 3, 4, 7, 8, 9 and 10.
- Tier0 estimates are stated on every card that adds a tier0 test, and no card carries a raw test command; F5 removes card 10's tier0 test.
- Member glyphs and re-sign arrows hold on every Edit card.
