---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/orchcli/remotecontrol.go#turnOnRemoteControlForStrand
    summary: A request across hubs signs as the target hub's own REMOTECONTROL program over that hub's socket, so any orch of any hub acts on another hub's strands with no creel.trusted_hubs check, against PATTERN-agent-addressing.
    fix: "In turnOnRemoteControlForStrand, when parsed.Shortname is not this hub's shortname, refuse unless the caller is an orch strand (creelengine.IsOrchStrand) and the target hub's creel.trusted_hubs lists this hub's repository name. Read the target hub's list with creelconfig at the target hub's config dirs and match it with creelengine.ListsRepository, the check `lym creel hubs` already makes in internal/creelcli/hubsverb.go:109. Read this hub's repository name through internal/hubregistry/repository.go. The refusal names the way forward: add this hub's repository to the target hub's creel.trusted_hubs. Add one row to TestRemoteControlOnStrand for an untrusted other hub that queues nothing. Unverified: the exported name of the hubregistry repository-name reader, and whether the creelconfig loader can be called from orchcli without a new import edge that PATTERN-fabric-boundary or PATTERN-config-layers forbid. Read both before writing the check."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/remotecontrol.go#callerStrand
    summary: The caller is placed only among the strands of the hub the working directory resolves to. A non-orch strand that runs the verb from another hub's worktree is judged to be in no pane, so it may name any strand of that hub; a self request made that way misfires.
    fix: "Make callerStrand place the calling process among the strands of every hub on this machine that it could sit in, not only location.HubPath. On Linux, take the shortname of $LYM_STRAND_NAME when it parses, look up that hub's path with creelcli.HubPathOf, and run creelengine.PaneOf over that hub's creelcli.HubStrands as well as over the working directory's hub. A pane found in either hub is the caller. Keep the environment branch off Linux as it is. turnOnRemoteControlForStrand then refuses a non-orch caller naming another strand, and computes self as caller == strandName, whichever hub's directory the verb runs from. Add a TestRemoteControlOnStrand row where callerStrand returns a strand of another hub than the working directory's, naming a third strand of that hub, and expect the only-for-itself refusal with nothing queued."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/orchcli/remotecontrol.go#turnOnRemoteControlForStrand
    summary: "The verb lets a process in no strand's pane name any strand. The board entry opens it only to the strand itself and to an orch, and no record entry licenses the wider access."
    fix: "In turnOnRemoteControlForStrand, refuse --strand when callerStrand returns an empty caller, with a way forward: run it from an orch's pane, or from the named strand's own pane. Drop the matching sentences from the rc-on Long text (\"a process in no strand's pane may too\"), from the # Remote control section of internal/orchcli/doc.go and from the function's doc comment. Change the TestRemoteControlOnStrand row ProcessOutsideEveryPaneMayNameAnyStrand into a refusal row that queues nothing. The RC click path, which runs turnOnRemoteControl and not this function, keeps signing as the program."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/remotecontrol.go#queueRemoteControl
    summary: "Only the pane mark guards against a repeat, and creel sets it only after the session connects. A second call before then, such as a self call made twice in one turn or a retry after a queued report, queues a second remote-control command into a session that is already connecting."
    fix: "In queueRemoteControl, before injecting, refuse when the strand's hub already holds a queued remote-control inject for strandName. Read it through a new seam that lists the receiver's queued injects from creel, or answer with that inject's id and its outcome \"queued\" instead of queuing again. Unverified: the creel Go client has no verb that lists a receiver's queued injects, and Store.Queued is reachable only inside the daemon. The fix needs either such a verb or a lookup through `lym creel log` filtered by receiver; read internal/creelcli/goclient.go's Log first."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/orchcli/remotecontrol.go#queueRemoteControl
    summary: "The board entry asks the verb to report whether the session recorded its remote control connecting. A caller naming itself never gets that report: a later call refuses with already-on instead of reporting connected."
    fix: "In queueRemoteControl, when self is true and the strand's pane already carries the mark, return ok with the fields strand, remote_control_name and connected: true instead of alreadyOnError. Keep the refusal for every other caller and for the RC click. Update the self note in the same function, which says a later turn refuses, and the rc-on Long text and the orchcli doc.go section that describe the self case. Add a TestRemoteControlOnStrand row: the caller names itself, the strand is already marked, and the verb reports connected true with nothing queued."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/goclient.go:194
    summary: "The GoClient.InjectCommand doc still says the command runs in the orch strand receiver, though the diff now uses it to queue the remote-control command into any strand."
    fix: "Reword the first line of the GoClient.InjectCommand doc comment to: InjectCommand queues command to be run in the strand receiver at its next idle and returns the inject's id."
  - id: F7
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/remotecontrol.go#remoteControlOnCmd
    summary: "--strand \"\" passes the one-required flag group but takes the click branch with empty click flags, and fails with a tmux client error instead of a refusal naming the empty strand."
    fix: "In remoteControlOnCmd's RunE, branch on cmd.Flags().Changed(\"strand\") instead of strandName != \"\". An empty name then reaches turnOnRemoteControlForStrand, whose agentname.Parse refusal names the way forward."
---

### [BLOCKING] A request across hubs bypasses creel's cross-hub trust

**Location:** `internal/orchcli/remotecontrol.go#turnOnRemoteControlForStrand`, with `wireOtherHub` and `remoteControlClient`

**Issue:** For a strand of another hub, `hubOf` wires a receiver at that hub's prime worktree, and `remoteControlClient` opens a program client there that claims `<other shortname>:REMOTECONTROL`.
The other hub's daemon sees a process in none of its own panes with a well-formed claim under its own shortname, so `resolveSender` makes it a local program sender (`internal/creelengine/identity.go:91-92`), privileged to inject into any strand.
`PATTERN-agent-addressing`'s "Across hubs" rule gives authority over another hub's agents only to the exact orch names of a hub that `creel.trusted_hubs` lists, with every delivery confirmed by the sending daemon.
Creel's own inject verb refuses another hub's receiver for the same reason (`refuseOtherHub` in `internal/creelengine/crosshub.go`).
The change description records skipping the trust check as a design decision ("A request across hubs does not require the target hub to be in `creel.trusted_hubs`").
No `Pattern-Departure:` trailer is on the range, and the board entry's cross-hub goal ("so one orch can turn it on for another hub's orch") can be met within the trust rule.

### [MEDIUM] The caller is judged only among the working directory's hub's strands

**Location:** `internal/orchcli/remotecontrol.go#callerStrand`

**Issue:** `callerStrand(location.HubPath)` lists only the strands of the hub the working directory resolves to.
Take a non-orch strand of hub A that runs `rc-on --strand B:...` from a worktree of hub B, which `wireCLI` accepts as a drivable worktree.
It gets caller `""` and signs as B's program, and B's daemon accepts the claim from a process in no B pane, so the "itself or an orch" limit does not hold there.
It also contradicts the change description's claim that only an orch or a process in no pane may make a request across hubs.
The same placement misfires for self requests:
- A non-orch strand naming itself from another hub's directory signs as its own hub's program, which that daemon refuses with `ErrProgramClaimInStrandPane` (`identity.go:79-84`).
- An orch naming itself from another hub's directory gets `self` false, and waits the whole `--timeout` for a command its own running turn holds back.

### [MEDIUM] A process in no strand's pane may name any strand

**Location:** `internal/orchcli/remotecontrol.go#turnOnRemoteControlForStrand`

**Issue:** An empty caller passes the identity check and signs as the program, so a terminal outside every pane may turn Remote Control on for any strand, here or in another hub.
The board entry opens the verb "to the strand itself and to an orch"; the record has no `Added after Discussion` entry that widens that.
This access is also the route by which the defect in the finding above escapes the limit.

### [LOW] A repeated request queues a second remote-control command

**Location:** `internal/orchcli/remotecontrol.go#queueRemoteControl`

**Issue:** `queueRemoteControl` refuses only a pane that already carries the RC mark, which creel's delivery sets after the session records its connection (`internal/creelcli/delivery.go` `turnOnRemoteControl`).
Every call before then queues another command, and creel types each one in turn into a session already connecting or connected.
The self note invites a later call, and a "queued" report after a timeout invites a retry.

### [LOW] A self request never reports whether the session connected

**Location:** `internal/orchcli/remotecontrol.go#queueRemoteControl`

**Issue:** The board entry asks that the verb "reports whether the session recorded its remote control connecting".
A self request returns `outcome: queued` alone, which is unavoidable within the turn.
But the follow-up call that the note itself suggests refuses with "already on" instead of reporting the connection, so a strand can learn it connected only from a refusal.

### [LOW] The Go client's InjectCommand doc still names only orch strands

**Location:** `internal/creelcli/goclient.go:194`

**Issue:** The doc reads "queues command to be run in the orch strand receiver".
`Store.InjectCommand` now takes the remote-control command for any strand, and `injectRemoteControlCommand` calls this method for non-orch strands.

### [NIT] An empty --strand falls through to the click path

**Location:** `internal/orchcli/remotecontrol.go#remoteControlOnCmd`

**Issue:** `MarkFlagsOneRequired("strand", "client")` counts `--strand ""` as set, but `RunE` tests `strandName != ""` and takes the click branch with empty `--socket`, `--tmux` and `--client`.

## Rejected

- Merge danger, blast radius `creel`: the diff also changes the RC click's verb and flags, but `TestRemoteControlOnVerb_QueuesForTheClientsPaneWithoutMarkingIt` drives the click's argv through the new flag groups. No break outside creel was found that the word misses.
- A missing test for the real `callerStrand`: no lens found it critical, since the daemon independently refuses a program claim from a non-orch pane of its own hub. The tests for the identity fixes above are named in those findings' fixes.
- The cross-hub path when the target hub's daemon or prime worktree is down: `NewProgramClient` starts the daemon on demand, and `wireOtherHub`'s failures are wrapped with the strand named. No wrong state results.
