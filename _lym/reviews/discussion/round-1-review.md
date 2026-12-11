---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:66
    summary: "D3's end and relaunch pass D4's scope check on the identity record, then act through reed, which targets the paneId stored in the tent-writable reed.json, so a task strand that repoints its child's paneId kills or respawns a pane it did not start (internal/reedengine/strand.go:493-494, killStrandPanes; hold.go RelaunchStrand)"
    fix: "In D3 (and D4's rationale), add that the broker resolves the target pane of an end or relaunch from the target strand's identity record, never from reed.json: before it acts it reads the live pane the identity record names on reed's server, and it refuses the request when reed.json's paneId for that GUID differs from it, or when another reed.json entry shares that pane. State it as a Bound naming reed.json's paneId and cmd as tent-writable inputs the act never trusts. Extend the tmux-tier acceptance criterion: the forging process also rewrites its own child's paneId to another strand's pane, and the brokered end of the child leaves that other pane alive."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:99
    summary: "D5 lets a tented caller set the run flags of shuttleengine.Spec without listing them. NameOverride can mint an orch-named strand, whose identity record then carries orch scope and mail authority. Parent redirects the child's parent mail. ResumeRunDir is a directory the host reads, against D5's own Bound. ResumeSessionID takes over another session. The hook command fields carry shell commands (internal/shuttleengine/spec.go:94-149)."
    fix: "In D5, replace the run flags of shuttleengine.Spec with a closed list of the Spec fields a start request may carry, each with its bound, and name the fields the broker sets itself or refuses: NameOverride refused, so reed names the strand from the checked role alone; Parent set by the broker to the run's parent as today, never from the request; ResumeSessionID and ResumeRunDir refused on start; ContextAfterCompaction, TurnHookCommand and RemoteControlName refused or set only by lym; Display limited to the caller's own worktree session. Add rows for a NameOverride, Parent and ResumeRunDir request to the broker table criterion."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:64
    summary: "D2's Rationale rests the identity record's integrity on the launch check refusing a tent that can write the per-user state directory. That check belongs to tenter-placeholders-state-probe, which Scope puts out and this entry does not depend on. On this tree guardedPaths holds no per-user state path (internal/shuttleengine/tenter.go:279-315), so a policy granting it lets a tent forge an orch identity."
    fix: "In D2, make the guard this task's own: the launch and revival check adds D2's identity directory (and, for D7, the reed socket paths of F7) to the paths a tented session must not write or redirect, through guardedPaths in internal/shuttleengine/tenter.go. Rewrite D2's Rationale to cite that check instead of tenter-placeholders-state-probe. Add to the D7 check-start acceptance criterion a policy with a write grant over the identity directory, which is refused naming it. Name as unverified whether T10's later probe of the whole per-user state directory then makes this entry redundant."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:51
    summary: "D2 names no key for the identity record and no freshness check. Tmux pane ids are per server, are reused after a server rebirth, and repeat across every hub's server in the one per-user directory. Reed also clears a pane binding at hold, reconcile and rebirth without removing the strand (reed hold.go:53, reconcile.go:160-165). So a record can come to name a process that is not its strand."
    fix: "In D2, state the record's key and its check. Key it by the hub's reed server socket and pane id. Store the pane's process pid with the strand's name, worktree and starter. The broker accepts a record only when its socket is the server the daemon read and its pid equals the live pane pid that server reports. Reed rewrites the record wherever it binds a pane (add, resume, relaunch, unhold), and removes it wherever it clears a binding (hold, reconcile, conflict repair, rebirth), as well as with the strand. Say that a record whose pid does not match refuses the request."
  - id: F5
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:82
    summary: "D3's Bound that every step of a replayed line runs inside tenter is false when the host runner finds no tenter on its PATH: RevivalWrap returns the tent-edited line unwrapped and launchWithTenter starts the session untented, each with only a Warn (internal/shuttleengine/tenter.go:173-176, 230-233), and D3 refuses start and relaunch only while the switch is off."
    fix: "In D3, extend the refusal: the broker refuses start and relaunch while the switch is off or while the host runner finds no tenter, and a brokered launch or replay never takes the warn-and-run-untented path. State it in D3's Bound, naming the host runner's PATH as inherited from the daemon's starter. Add a row to the broker table criterion: a start and a replay with the switch on and no tenter found are refused."
  - id: F6
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:131
    summary: "D7 places canaries from outside the tent before every code-run confinement, but lym gate test and every hubgeom.CodeRunConfiner caller (webster and loom rename checks, drift, harden) resolve the confinement in-process inside the tented session (internal/gatecli/tenting.go:40), where a correct policy forbids making the canary, so every gate run of a tented session would fail."
    fix: "In D7, run the canary check only from a process outside every tent: at each tented launch and revival in the host runner, and at a code-run confinement resolved outside a tent. For a code-run confinement resolved inside a tent (tenting.Inside), skip the canary and state in D7's Bound that the inner tent reaches no more than the outer one, whose launch already passed the check. Change the D7 acceptance criterion so its code-run case runs both outside a tent, refused, and with the tent mark set, where it makes no canary."
  - id: F7
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:138
    summary: "D7's canaries miss three ways into reed's server. A connect grant on reed's existing socket file reaches it (trial section 2: the granted socket file connects). A write grant on a socket directory keeps remove-file and make-socket (tenter grants.go:22), so the tent can replace reed's socket with its own and feed host reed and the broker forged pane pids. And reed's server may listen under a TMUX_TMPDIR other than the checking process's (internal/reedengine/socketfile.go:15-25)."
    fix: "In D7, widen the check. Probe a connect to reed's own server socket path as reed's geometry resolves it, besides the canaries. Place a canary in the directory of that socket too. Add both tmux socket directories and reed's socket directory to the paths the launch check refuses a tent to write or redirect, so no tent can remove and rebind a socket there. Rewrite D7's Rationale, which claims a granted socket is the only way in, and its Bound. Narrow the Goal's no tmux socket of the user's to the sockets those checks cover, or name the user's other tmux servers under an arbitrary -S path as a stated bound."
  - id: F8
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:101
    summary: "D5's typed start spec cannot carry a gated run. shuttleengine.GateSpec entries hold Go gates and an Expired func, and Spec.HoldDeferral is a func (internal/shuttleengine/gate.go:71-105, spec.go:129). Yet webster's master start is StartGated (internal/webstercli/cli.go:187), and loom, seat, weaver and sheddriver start gated runs. The record never says whether webster and loom's agent steps, both named in Scope, are served or refused."
    fix: "In D3 and D5, decide how a gated run started from a tent is held. One option is a closed set of named gate kinds the host runner composes from the target's own records, each listed with what it reads. The other is refusing a gated start inside a tent through D6's refusal, with the host shell as the way forward. Then correct Scope's list of routed verbs to match, naming each of webster, loom's agent steps and burler as served or refused."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:70
    summary: "D3's end of every strand of one run, removing the run's tmux session as teardown does, contradicts D4's rule that a task strand ends only strands it started, since that session holds the loom driver and strands the dobby started."
    fix: "In D3's end bullet, limit the run-wide end and the removal of the run's tmux session to an orch caller over a run it parents, and say a task strand's end takes one strand it started."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:133
    summary: "D7 leaves two tool facts unpinned. The in-tent connect without needing a tmux binary names no mechanism, though tenting's Check runs probeScript through sh, which cannot connect to a unix socket (internal/tenting/tenting.go:870-896). And the claim that tenter's start skips a missing socket-file grant cites nothing, while tenter's cli/doc.go:29 speaks only of read-only paths."
    fix: "In D7, name the program the probe runs inside the tent to connect, such as a hidden lym verb run under the same confinement, and record that it is runnable inside the tent. Pin the missing-grant behaviour with the tenter source or test that shows it, or a recorded run and its output. Add both to D7's Constraints line with their pins."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:111
    summary: "D5 adds a join by run id but does not say what becomes of shuttle's existing re-join verbs Attach, AttachIfLive, AttachGated and ProbeGated, which drive the run loop in the calling verb and so need reed in-process: a tented caller of them would either fail on D7 or race the host runner's loop."
    fix: "In D5 or D6, state that inside a tent each existing attach entry point becomes the broker join by run id, waiting on the run's files and list, or refuses through D6. Name that a tented verb never drives a run loop the host runner holds."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:46
    summary: "D1 relies on hubgeom.RefuseHubDaemonInTent, which reads the clearable LYM_TENTED mark. In the window after a binary replace, a tented process that clears the mark can start a creel daemon inside its tent, given a socket grant on creel's directory. The dobby then sees a daemon answering and starts none, and broker requests and hub mail go to it."
    fix: "In D1, add a bound that keeps an in-tent daemon off creel's socket: the launch check adds creel's hub socket directory to the paths a tent must not write or redirect, and D1's Bound names it. Name as unverified whether tenting's writable probe, which tests file creation, catches a tenter socket-only grant (make-socket and remove-file without write); if it does not, the probe must also test binding a socket there."
  - id: F13
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:176
    summary: "The acceptance criteria never reach the relaunch kinds of D3, the replay of a tent-edited stored line included, which guards an escape. They never reach D6's refusal of a verb with no broker request, creel's client making no reed read in a tent, or D5's keep-warm exit and later join by run id."
    fix: "Extend the existing criteria rather than adding tests per case. The tmux-tier test also edits a child's stored cmd in reed.json, asks for a replay, and asserts the replayed pane line opens with the tenter wrap. It also lets the caller's wait pass its cap and joins the run by id. The broker table gains a relaunch row for each kind. Add a Review bullet that a verb with no broker request refuses inside a tent naming the host shell."
  - id: F14
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:105
    summary: "D5 says the runner's argv is built from the request's values alone, but not how the prompt text reaches the runner. Linux caps one argv string at 128 KiB. The runner also writes the run directory under the target worktree's .lym, which a tent can replace with a link, and the record states no bound for these host writes."
    fix: "In D5, state where the runner takes the prompt from, such as a file the broker writes in a directory outside every tent's grants and passes by path, never the prompt in argv. Add to D5's Bound that the runner writes the run directory under the target's .lym as a host-started batten run does today, with that exposure named. Name as unverified the largest prompt a brokered start carries."
  - id: F15
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:89
    summary: "D4 grants an orch reach over a run by fabric's origin record, which is _lym/fabric/origin.json in the run's own worktree (internal/fabriclayout/hubpaths.go:233-245). The task's tent can write and commit it, so a task can choose which orch may end or relaunch its strands, and the record states no bound for this."
    fix: "In D4, read a run's parent worktree from a record no tent of that run can write, such as batten's status files in the prime or the board entry's parent, or state as a Bound that a task can redirect only which orch acts on its own run."
  - id: F16
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:43
    summary: "D1's retry covers a daemon that does not answer, not one still on the old binary, which answers a broker verb with an unknown-verb refusal until its binary check exits it and a dobby tick, backing off to a minute, restarts it."
    fix: "In D1, say the broker client treats an unknown-verb answer like no daemon answering: it retries under the keep-warm cap, then fails naming the dobby and the host shell's creel start."
  - id: F17
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:146
    summary: "D8 says that with shuttle.tenting off no verb asks the broker, but a session started tented keeps its tent mark until the switch restart reaches it, so by D6 it still asks the broker, and D3 refuses its start and relaunch."
    fix: "In D8, say that once the switch is off a session still carrying the tent mark asks the broker and has start and relaunch refused until its restart, and name the refusal's way forward."
---

### [BLOCKING] end and relaunch act on the pane id the tent writes

**Location:** `_lym/discussion/decision-record.md:66` (D3, D4)
**Issue:** D2 bars `reed.json` from placement, but D3's `end` and `relaunch` run through shuttle's stop and reed's removal and relaunch.
Reed collects each strand's `PaneID` from the loaded state, and `killStrandPanes` kills those panes, limited only to the worktree's own session.
So a task strand that rewrites its own child's `paneId` to the loom driver's or another strand's pane passes D4's starter check while the host kills or respawns that other pane.
All four lenses found this.

### [BLOCKING] The typed start spec's run flags are unbounded

**Location:** `_lym/discussion/decision-record.md:99` (D5)
**Issue:** `NameOverride` is forwarded verbatim to reed as an explicit role segment or full name, and D2 makes the name reed writes into the identity record the trust root.
A task can therefore mint an orch-named strand with an orch's broker scope and mail authority, which D5's role-field check never sees.
`Parent`, `ResumeRunDir`, `ResumeSessionID` and the hook command fields widen the request in ways D5's Bound denies.

### [BLOCKING] D2's integrity rests on a check this tree lacks

**Location:** `_lym/discussion/decision-record.md:64` (D2 Rationale)
**Issue:** `guardedPaths` probes no per-user state path.
The refusal D2 cites is `tenter-placeholders-state-probe`'s, which has not run, which Scope puts out, and which this entry does not depend on.
A policy with a write grant over the per-user state directory therefore lets a tent write an identity record naming an orch for its own pane.

### [BLOCKING] The identity record has no key and no freshness check

**Location:** `_lym/discussion/decision-record.md:51` (D2)
**Issue:** Pane ids restart with a reborn server and repeat across hubs, while the record lives in one per-user directory.
Reed clears pane bindings at hold, at reconcile and on rebirth, and its own comment names the collision of stale bindings with reborn pane ids.
D2 removes the record only with the strand, and states no binding to the server and pane pid that the daemon could verify.

### [BLOCKING] A brokered replay or start runs untented when the runner finds no tenter

**Location:** `_lym/discussion/decision-record.md:82` (D3 Bound)
**Issue:** With the switch on and no tenter on the runner's PATH, `revivalLine` returns the unwrapped stored line, which the tent can edit, and `launchWithTenter` starts the session without tenter.
The runner's PATH is the daemon's, inherited from the dobby, not the caller's.

### [BLOCKING] The code-run canary cannot be made from outside the tent

**Location:** `_lym/discussion/decision-record.md:131` (D7)
**Issue:** `lym gate test` and the `hubgeom.CodeRunConfiner` callers resolve the confinement in-process inside the tented session.
No outside process exists there, and a correct policy forbids making a socket under the tmux directories.
So every gate run of a well-confined session would be refused or error.

### [BLOCKING] The canaries miss three ways into reed's server

**Location:** `_lym/discussion/decision-record.md:138` (D7 Bound and Rationale)
**Issue:** The trial shows a granted socket file connects, and the canaries never test reed's own socket.
tenter's `write` access keeps remove-file and make-socket, so a tent can replace reed's socket.
The trial also shows a domain connects to a socket it bound itself.
An impostor server would then answer the daemon's pane-pid reads, which breaks D2's placement too.
The canary directories also follow the checking process's `TMUX_TMPDIR`, not the one reed's server was started under.

### [BLOCKING] A gated run cannot travel as a typed spec

**Location:** `_lym/discussion/decision-record.md:101` (D5)
**Issue:** Webster's master start and the loom, seat, weaver and sheddriver starts are gated, with Go gate values and callbacks that no JSON request carries.
Scope routes webster and loom's agent steps through the broker, but no Decision says how their gates reach the host runner, or that they refuse inside a tent.

### [MEDIUM] A run-wide end contradicts the task scope

**Location:** `_lym/discussion/decision-record.md:70` (D3 `end`)
**Issue:** Removing the run's tmux session ends strands a task did not start, against D4.

### [MEDIUM] D7's probe mechanism and the missing-grant fact are unpinned

**Location:** `_lym/discussion/decision-record.md:133` (D7)
**Issue:** The probe runs as a POSIX shell script, which cannot connect to a unix socket, and D7 names no program in its place.
The claim that a missing socket-file grant grants nothing has no pin, so each later round repeats the experiment.

### [MEDIUM] The existing attach entry points are left undecided

**Location:** `_lym/discussion/decision-record.md:111` (D5)
**Issue:** `Attach`, `AttachIfLive`, `AttachGated` and `ProbeGated` drive a run loop in the caller.
Inside a tent they would fail on D7 or race the host runner, and D5's join by id does not say it replaces them.

### [MEDIUM] An in-tent creel daemon can take the socket

**Location:** `_lym/discussion/decision-record.md:46` (D1)
**Issue:** The in-tent start refusal reads a mark the tent can clear.
After a binary replace, an in-tent daemon given a socket grant on creel's directory answers the dobby's probe, and so receives broker requests and the hub's mail.

### [MEDIUM] The acceptance criteria miss relaunch, D6's refusal and the join path

**Location:** `_lym/discussion/decision-record.md:176`
**Issue:** No criterion pins that a replayed line the tent edited runs wrapped, which guards an escape.
None pins D6's refusal, creel's client making no reed read in a tent, or D5's capped exit and join.
The fix extends the existing broad tests and asks for no test per case.

### [MEDIUM] The prompt transport and the runner's writes are unstated

**Location:** `_lym/discussion/decision-record.md:105` (D5)
**Issue:** An argv string is capped at 128 KiB on Linux, and D5 builds the runner's argv from the request's values alone.
The runner's writes into the target's `.lym` follow a path the tent controls, and no bound names that.

### [LOW] The orch scope reads a record the run's tent writes

**Location:** `_lym/discussion/decision-record.md:89` (D4)
**Issue:** The origin record lives in the run's own `_lym`, so the task's tent decides which orch may act on its run.

### [LOW] The old-binary daemon window is not covered

**Location:** `_lym/discussion/decision-record.md:43` (D1)
**Issue:** An unknown-verb answer is not a failed connect, so D1's retry does not cover it.

### [LOW] D8 overstates the switch-off case

**Location:** `_lym/discussion/decision-record.md:146` (D8)
**Issue:** A session still marked as tented keeps asking the broker after the switch goes off, and has start and relaunch refused.

## Verdicts on the focus entries

- Records the broker and runner read or write: reed state's `paneId` and `cmd` (tent-writable, F1, F5), the identity record (F3, F4), the run directory under `.lym` (F14), the origin record (F15), the run's loom record and the hub's account map (Bolt-guarded, not a defect), and output paths (existence only, not a defect).
- D2's placement bound fails on this tree (F3), and identity records can name the wrong process after pane reuse (F4).
- Run flows: start, list, end and relaunch serve `await-forks`, ungated `shuttle run`, the gate fixer and tender's replay. Gated runs (F8) and the attach entry points (F11) are unserved. Hold, wait mark and operator activity stay inside the host runner's loop, so they are not a defect. Ending a strand the caller did not start is the orch's alone, and D3 conflicts with that (F9).
- D7's canaries: F6, F7 and F10.
- D1: the prime's dobby never exits and one creel daemon serves the hub, so the prime and a hub with no beam are covered wherever the prime's dobby runs on this machine, which is not a defect. The old-binary window (F16) and an in-tent daemon (F12) are findings.
- D5's attack surface: F2 and F14. A join by id reads files the caller's own tent already reaches and lists through the scoped `list`, which is not a defect.
- Acceptance criteria: F13.
