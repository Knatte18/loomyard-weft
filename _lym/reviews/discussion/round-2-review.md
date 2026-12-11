---
verdict: BLOCKING
prior:
  - id: F1
    status: open
    answer: "End now takes the record's pane. But reed's relaunch still kills the reed.json paneId it replaces, and the load-time conflict repair and untracked-pane reap that every brokered op runs still act on reed.json bindings. Carried as R2."
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
    answer: "D2 now holds a binding with a pid check. It still names no key, and no lookup from a pane to its record. Reed rebinds the record from the GUID in the tent-writable reed.json, so a record can be bound to a pane in another worktree. Carried as R1."
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
    answer: "The gated kinds are named, but D5 marks it unverified that each can be rebuilt in a host runner from disk, lists nothing of what each reads, and Scope leaves burler's start unverified. Carried as R3."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
findings:
  - id: R1
    carries: F4
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:60
    summary: "D2 names no key for the identity record and no lookup from a pane to its record. Reed sets the binding at resume, replay and relaunch for the strand GUID it reads from the tent-writable reed.json (internal/reedengine/lifecycle.go Resume; hold.go:103). A task that gives an entry in its own reed.json its orch's strand GUID therefore gets the orch's record bound to a pane in the task's session, and the broker places that pane as the orch."
    fix: "In D2, state where a record is filed under the per-user directory every hub shares, and how the broker finds the record of the pane it resolved: for example, a scan of the records that name the daemon's server and that pane id. The pane options carry only the strand's name (internal/reedengine/paneoptions.go), so a pane-option key is no lookup. Add to D2 that a record holds the worktree whose reed state created it, and that reed sets or clears a binding only on a record whose worktree is its own engine's anchor and whose socket is its own server. Reed never creates a record at resume, replay or relaunch. Add a step to the tmux-tier criterion: a process in a task's pane tree rewrites a strand GUID in its reed.json to another worktree's strand, a resume runs, and the process is still not placed as that strand."
  - id: R2
    carries: F1
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:98
    summary: "D3's Bound says no act trusts reed.json's paneId, and that does not hold. RelaunchStrand's launch kills the previous pane named by reed.json's paneId (internal/reedengine/spawn.go:94 and :101, killReplacedOwnWindowPaneLocked). Every brokered end, start or relaunch also loads reed.json, whose conflict repair clears the first-listed loser's binding (reconcile.go:167-200), and then runs reconcile, which reaps the now-untracked pane (hold.go:61, spawn.go:90). So a task can have the loom driver's pane in its run's session killed, and the tmux-tier criterion's assertion that the other pane survives fails. Relaunch also requires reed.json's Held flag (hold.go:108-110), which the tent can clear."
    fix: "In D3, have the broker hand reed the previous pane of a relaunch from the identity record's binding (empty when unbound) as well as an end's pane, so the launch's replaced-pane kill never reads reed.json. Have reed's reconcile, in a brokered op, count a pane as tracked when a live identity-record binding on its server names it, so the untracked-pane reap spares it. Rewrite D3's Bound to name paneId, cmd and Held as tent-writable inputs. Say that the reaches left, a cleared Held that blocks relaunch of the run's own strands and a reap of an unbound pane, stay within the target worktree's own session, with the host shell as the way forward. Keep the tmux-tier step of the paneId rewrite. Unverified: that reconcile can read the identity directory without a lock order problem against reed's op lock, which I did not trace."
  - id: R3
    carries: F8
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:156
    summary: "D5 leaves the fact its gated kinds rest on to be found out later: it is unverified that each step's start can run in a host runner from the target worktree's state on disk. Webster builds its gate from batches it holds in memory, and loom's gates come from its wiring. D5 lists nothing of what each kind reads, and Scope line 20 leaves burler served by whichever its start is (unverified). The rubric flags a deferred research question, and F8 asked that each kind be listed with what it reads and that burler be named served or refused."
    fix: "Research and record in D5, with the code each answer rests on, what the host runner reads to rebuild the spec, prompt and gate of `webster` (internal/webstercli and internal/websterengine) and of `loom-step` (internal/sheddriver agentshuttle.go and loom's wiring). Do the same for loom's own master start through runnerMasterStarter (internal/loomcli/cli.go:258-267). A kind whose gate cannot be rebuilt from disk is refused through D6, and Scope lists it under the refused starts. Trace burler's start in internal/burlercli and name it in Scope as an ungated start, a named kind or refused. Drop both unverified lines. Unverified: whether webster's batches are on disk, which I did not read."
  - id: R4
    severity: BLOCKING
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:122
    summary: "D4 lets an orch start a loom driver in a run it parents, but no D5 request form carries that start. Loom's driver spec sets NameOverride and Requires (internal/loomcli/driverspec.go:60 and :63), which D5 refuses in an ungated spec and the broker-table criterion asserts refused, and the driver start is neither `webster` nor `loom-step`."
    fix: "Either add to D5 a named `loom-driver` start kind whose host runner runs loom's own driver start (internal/loomcli/start.go) for the target run, and give the broker-table criterion a served row for it, or drop the loom-driver clause from D4's orch bullet and name the driver start among Scope's refused starts through D6."
  - id: R5
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:163
    summary: "D5 writes each prompt to a file in a directory outside every tent's grants, but only D7's guarded paths enforce that a tent cannot write a directory, and D7's list leaves this one out. A tent whose policy grants that directory can replace another caller's prompt file, an orch's start in a run it parents for example, before that runner reads it, and inject a prompt outside its D4 scope. D5's Bound also leaves the largest prompt unverified, though creel caps one request line at 1 MiB (internal/creelengine/protocol.go:63, maxRequestBytes)."
    fix: "In D5, name the prompt directory as an internal/lymdirs directory (new), and add it to D7's guarded list and to the D7 criterion's refused write-grant row. Or hand the runner the prompt over an inherited pipe, so no prompt file exists. Replace D5's line that the largest prompt is unverified with the bound creel's request line sets: maxRequestBytes, 1 MiB, holding the JSON-escaped prompt with the rest of the request."
  - id: R6
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:196
    summary: "D7 runs its connect check at each tented launch and revival in the host runner. Most tented sessions are launched by host verbs (loom driver, orch start, dobby agents) or revived by reed's resume through RevivalWrap in reedcli, battencli and areacli, not in the runner. The revival and code-run check starts also pass no guarded paths (internal/shuttleengine/tenter.go:182 and :90 pass nil), so adding paths to guardedPaths covers launches only. D2's integrity, which rests on the launch and revival check, therefore fails at every replay."
    fix: "In D7, put the guarded-path probe and the connect and bind check in every check start made outside a tent, whatever its caller. That means launchWithTenter's checkSessionStart for every launch, host runner included; revivalLine's checkStart for every revival, with guardedPaths passed where it passes nil today; and codeRunConfinement's checkStart for a confinement resolved outside a tent. Reword D5's 'with the check of D7' to match. Extend the D7 criterion with a revival case: a replayed line under a policy granting the identity directory or `tmux-<uid>` is refused."
  - id: R7
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:210
    summary: "D7 misses a connect grant on an existing socket file other than reed's, such as the user's default server `default` or another hub's socket in `tmux-<uid>`. It is no canary, not reed's socket and no write or socket grant, and the landlock trial shows a granted socket file connects (docs/research/platform/landlock-trials-2026-12.md section 2). D7 also misses a user server under a TMUX_TMPDIR the checking process does not see (internal/reedengine/socketfile.go:15-25), while its Bound names only an arbitrary -S path. The Goal and D6's Bound both fail."
    fix: "In D7, have the process outside the tent list the sockets present in each checked directory at the check, and have the in-tent probe connect to each besides the canaries and reed's socket. Refuse a connect the same way, naming the socket. Add to D7's Bound a tmux server under a TMUX_TMPDIR lym's process does not see, beside the -S path, as not covered, and narrow the Goal's first sentence to the directories D7 checks. Add a row to the D7 criterion: a policy granting one existing socket file in the test `tmux-<uid>` is refused naming it."
  - id: R8
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:182
    summary: "D6 turns Attach, AttachIfLive, AttachIfLiveGated, AttachGated and ProbeGated into D5's join by run id, waiting on the run's files and list. But a gated run's outputs existing does not mean its gate passed (internal/shuttleengine/relaunch.go:70), and the gate verdict lives only in the host runner. A tented loom-step or webster caller therefore takes a run whose gate failed, or is still re-prompting, as done. The attach callers also find a run by its output-file set and hold no run id (attach.go:97-110). And the join drops the superseded-strand removal Attach and AttachGated run before a not-found answer (attach.go:200-205)."
    fix: "In D5 and D6, have the host runner record the run's result in the run directory, its gate verdict included, and have the tented join take the run as finished only once that result is recorded, reading the outcome from it. Have the join find a run by its output-file set as attach does, through `list` or a broker answer. Have the host runner run the superseded-strand removal before a brokered start of an output-file set it matches, or state the skip as a Bound. Extend the tmux-tier criterion with a gated step: a run whose output files exist while its gate fails is not taken as done by the tented caller. Unverified: whether run.json records a gate verdict today, which I did not read."
---

### [BLOCKING] D2's identity record has no key or lookup, and reed rebinds it from a GUID the tent writes

**Location:** `_lym/discussion/decision-record.md:60`

**Issue:** D2 keeps the record per strand but never says where it is filed, or how the broker gets from the pane it resolved to that pane's record. Reed sets the binding at resume, replay and relaunch for the GUID listed in the worktree's own `reed.json`, which the tent can write. A task that renames an entry's GUID to its orch's strand GUID gets the orch's record bound to a pane in the task's session after the next host resume, with matching socket, pane and pid. Three lenses reached this independently. It carries F4, whose key and lookup questions the fix left open.

### [BLOCKING] D3's end and relaunch still act on reed.json bindings in the target session

**Location:** `_lym/discussion/decision-record.md:98`

**Issue:** Handing reed the record's pane covers only the end's own kill. The relaunch's launch kills the previous pane named by `reed.json`. Every brokered op's load runs the conflict repair, and its reconcile reaps a pane left untracked. So a task can have its run's loom driver pane killed, though D4 says it ends only strands it started. Relaunch also depends on `reed.json`'s tent-writable `Held`. It carries F1.

### [BLOCKING] The gated kinds rest on an unverified fact, and burler's start is untraced

**Location:** `_lym/discussion/decision-record.md:156`

**Issue:** D5 says it is unverified that webster's and loom's steps can be rebuilt in a host runner from disk, and Scope leaves burler's start unverified. Both are facts the design rests on, so they are deferred research questions under the rubric. F8 asked for each kind's reads and for burler's place. It carries F8.

### [BLOCKING] D4 grants an orch a loom driver start that no D5 request carries

**Location:** `_lym/discussion/decision-record.md:122`

**Issue:** The driver's spec sets `NameOverride` and `Requires`. D5 refuses both in an ungated spec, the broker-table criterion asserts a `NameOverride` start refused, and no named gate kind covers the driver start. D4 and D5 contradict each other on this start.

### [BLOCKING] D5's prompt directory is guarded by nothing

**Location:** `_lym/discussion/decision-record.md:163`

**Issue:** The record's own D7 Rationale says only a check holds a path out of a tent's reach, and D7's guarded list leaves out the prompt directory. A tent granted that directory can swap the prompt of another caller's brokered start. The prompt-size line also leaves open a fact creel's request cap already settles.

### [BLOCKING] D7's checks run at the wrong sites, and revival checks no guarded path

**Location:** `_lym/discussion/decision-record.md:196`

**Issue:** D7 ties the connect check to the host runner, while Scope covers every launch, revival and code-run confinement. Today's revival and code-run check starts pass no guarded paths at all (`internal/shuttleengine/tenter.go:182`, `:90`). So the identity, socket and creel directories D7 adds to `guardedPaths` are checked at launch alone, and every replay at the next reed start escapes them.

### [BLOCKING] D7 misses a file grant on another existing socket

**Location:** `_lym/discussion/decision-record.md:210`

**Issue:** A connect grant on `/tmp/tmux-<uid>/default` or another hub's socket passes the canary, reed-socket and bind probes, and the trial shows a granted socket file connects. A user server under a `TMUX_TMPDIR` lym's process does not see is also uncovered, and the Bound does not name it. The tent then reaches unconfined panes, which is what the Goal rules out.

### [BLOCKING] The join that replaces attach loses the gate verdict, the output-set match and the superseded removal

**Location:** `_lym/discussion/decision-record.md:182`

**Issue:** Waiting on output files and `list` reads a failed or re-prompting gated run as done, since files on disk do not mean the gate passed. Attach callers also hold no run id, and the superseded-strand removal disappears from the tented path. A tented loom step could then pass on work its gate rejected.

## Rejected

- existing-paths 2, the runner's writes through a linked `.lym`: F14 asked for exactly this exposure to be named in D5's Bound, and the fix did that. Every host-started run into a task worktree has the same exposure. The writes only create new run-id directories, and no lens showed an escalation from them, so this is no new BLOCKING finding.
- walkthrough 4, no channel named for the checked spec fields to reach the runner: valid but MEDIUM, and an incremental round admits new findings only at BLOCKING.
- walkthrough 6 and bound-breaker 6, relaunch needs reed.json's `Held`: folded into R2.
- walkthrough 5, no lookup from pane to record: folded into R1.
- interactions F-I5, the dobby does not restart the daemon once the switch is off: LOW, and an incremental round admits new findings only at BLOCKING.
- interactions F-I6 and bound-breaker 8, the join drops the superseded removal and has no run id: folded into R8.
- bound-breaker 5, the prompt size left unverified: folded into R5.
- bound-breaker 9, a server under another `TMUX_TMPDIR`: folded into R7.
- interactions F-I3 and walkthrough 7: merged into R6.
