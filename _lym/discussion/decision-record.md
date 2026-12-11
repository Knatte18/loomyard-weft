## Goal

Serve the strand broker from creel's daemon with detached host runners, and keep the daemon up while tenting is on

Takes: the identity records and directory names strand-identity-tent-check lands. D1 but the tented verb's retry: `internal/strandbroker` (new) mounted through `internal/creelcli`'s `daemonOptions` (daemon.go:93-109) the way `Delivery` is (seam.go:32-59), its verbs added to creel's protocol (protocol.go:15-118) and `dispatch` (server.go:389-558), `creelengine` still importing neither reedengine nor shuttleengine (seam_enforcement_test.go); the peer from `readPeer` (peer_linux.go:26) handed across the seam; each dobby tick in `primeTick` (beamcli/dobbyprime.go:54-63) starting creel's daemon through `creelcli.StartHubDaemon` (goclient.go:74-80) when none answers while `shuttle.tenting` is on. D2's placement steps: the caller's pane from peer credentials and pidfd and the pane pids the daemon reads from reed's server, the record found by a scan under the server's socket key matching pane id and live pid, fields parsed through `internal/agentname`, every refusal D2 names. D3 but the client: the closed request set, `end` and `relaunch` resolved from the target's record, reed handed the record's binding as the pane an end kills and the previous pane a relaunch replaces (spawn.go:94-101); reed's reconcile counting a live record-bound pane as tracked (reconcile.go:96-103); reed's resume restoring `paneId` from a live record binding before `planResumeLaunches` (lifecycle.go:195, 814-818); the switch-off and no-tenter refusals. D4 whole. D5 but the tented verb's join: the typed ungated spec and its refusals, the gated kinds `webster`, `loom-step`, `loom-arbiter` and `loom-driver`, the joined running run, the broker run directory with prompt and result, and a hidden detached host runner verb in loomcli resolved through `selfexec.LymBinary`, reaped with `proc.Reap` and registered with `runproc.ChildRecord` under a new runproc role, which runs `websterengine.Run` under webstercli's exported deps, `shedverbs.RunUntilStop` as `driverStep` does (drivewiring.go:420-428), the arbiter's start (shedarbiter/call.go:376), `startLLMDriverArm` (start.go:82), an ungated start after shuttle's attach probe (attach.go:97-241), and the relaunch kinds `replay` through `RevivalWrap`, `account` through shuttleengine's account move (accountrelaunch.go) and `loom-resume` through `resumeParkedDriver` (driverresume.go:103). D8's step here: `start` and `relaunch` refused with the switch off, naming the restart or the host shell. D9: the run files the note.
Delivers: creel's daemon serving `start`, `list`, `end` and `relaunch` to callers placed by kernel and identity record within D4's scope; host runners that hold brokered runs outside every tent and record their outcome, verdict and envelope in the broker run directory; reed's reap and resume sparing and restoring record-bound panes; the dobby restarting creel's daemon while tenting is on; the package docs of creelengine, creelcli and strandbroker; the D9 note in `closed-area`.
Exports: creelengine's broker verbs and broker seam, whose production caller is the daemon's `dispatch` and whose filler is creelcli's `daemonOptions` in this part; strandbroker's handler, whose production caller is creelcli in this part; reedengine's record scan and its end and relaunch given a pane, whose production caller is strandbroker in this part, and the reap and resume record reads, called by reedengine itself in this part; the hidden host runner verb and the runproc role, whose production caller is strandbroker's spawn in this part; webstercli's exported run deps, whose production caller is the host runner in this part; the tenting-gated creel start, whose production caller is beamcli's `primeTick` in this part.

## Scope

The part changes these packages:

- internal/strandbroker (about 1600 changed lines)
- internal/creelengine (about 550 changed lines)
- internal/creelcli (about 220 changed lines)
- internal/reedengine (about 300 changed lines)
- internal/loomcli (about 350 changed lines)
- internal/webstercli (about 60 changed lines)
- internal/shuttleengine (about 60 changed lines)
- internal/runproc (about 20 changed lines)
- internal/beamcli (about 120 changed lines)

## Decisions

### D1 — Creel's daemon carries the strand broker, and the dobby keeps it up

The broker's rules and handlers live in one new package, `internal/strandbroker` (new),
which the creel daemon process mounts through `internal/creelcli`, the way creel's `Delivery` seam is filled there.
The broker's requests are new verbs of creel's JSON-lines protocol on creel's existing socket.
`internal/creelengine` still imports neither `internal/reedengine` nor `internal/shuttleengine`:
it hands a broker verb to a seam, and `internal/creelcli` fills that seam with `internal/strandbroker` (new) over shuttle and reed.
While `shuttle.tenting` is on, each dobby tick starts creel's daemon when none answers,
so a daemon that exited on a binary replace comes back with no host-side creel verb.
A tented verb that finds no daemon answering, or a daemon that answers a broker verb as unknown, retries under its keep-warm cap,
then fails naming the dobby and the host shell's creel start as the way forward;
a daemon still on the old binary answers so until its binary check exits it and a dobby tick starts the new one.
A tent itself starts no hub daemon (`hubgeom.RefuseHubDaemonFromSession`).

Bound: the in-tent start refusal reads the tent mark, which a tented process can clear;
what keeps an in-tent daemon off creel's socket is D7's check at every launch, revival and code-run confinement, which refuses a tent that can write, redirect or bind a socket in creel's hub socket directory (D7).

Rationale: creel's daemon already runs outside every tent, one per hub, and already drives shuttle from there;
a tented session must already reach its socket to post mail, so the broker needs no grant beyond the one creel's mail needs.

### D2 — The caller is placed by the kernel and by reed's strand identity record

Reed writes a strand identity record at a strand's add and removes it with the strand:
the strand's GUID, full name, worktree, the strand that started it, and the hub's reed server socket path.
The worktree is the anchor of the reed engine whose add wrote the record.
The record also holds the strand's pane binding, its pane id and the pane's process pid.
Reed creates a record only at add, never at resume, replay or relaunch.
It sets or clears a binding only on a record whose worktree is its own engine's anchor and whose socket is its own server,
so a GUID a tent writes into its `reed.json` binds no record of another worktree.
Reed sets the binding wherever it binds the strand's pane: at add, resume, replay and relaunch.
It clears the binding when reconcile finds the pane gone from the record's server or kills it, at a hold of the strand, and at a server rebirth.
The repair of a conflicting binding in `reed.json` (`internal/reedengine/reconcile.go:188`) leaves the record's binding as it is, since `reed.json` is the tent's to write.
The strand's own fields outlive a cleared binding, so a held or unbound strand stays placed and scoped for `relaunch`.
A binding counts only on the server the record names, since pane ids restart with a reborn server and repeat across every hub's server.
The records lie in a named `internal/lymdirs` directory under the per-user lym state directory, beside reed's launch scripts,
each filed as `<socket key>/<guid>` under it, where the socket key is reed's tmux `-L` name (`internal/reedengine/geometry.go:21`).
Reed writes a record by an atomic rename under its own engine's op lock, and every reader reads without a lock,
so a read of the directory adds no lock order against reed's op lock.
Reed's existing `Parent` field and `LYM_PARENT` keep their meaning, the run's parent.
A broker request's caller is the strand whose pane process tree holds the connection's peer,
found from the peer credentials and pidfd as creel's peer resolution does (`internal/creelengine/peer_linux.go`),
with the pane's pids read from reed's tmux server by the daemon itself.
The broker finds that pane's record by a scan of the records under its server's socket key for the one whose binding names that pane id and that pane's live pid;
the pane's tmux options carry no GUID, only the strand's role, name, warning and colour (`internal/reedengine/paneoptions.go:44-71`), so no pane option is a key.
The broker accepts the caller's record only when its socket is the server the daemon read and its binding's pane and pid equal the caller's live pane and the pane pid that server reports;
a record whose binding does not match refuses the request.
The broker reads the caller's name, run slug, role and worktree only from that pane's identity record, parsed through `internal/agentname`.
`reed.json`, `LYM_STRAND_NAME`, `LYM_PARENT` and every value the caller sends are never read for placement.
A peer in no pane, a pane with no identity record, a program sender, and any caller off Linux are refused every broker request.

Bound: a strand started before this change has no identity record and cannot use the broker until it is started again.
A tent can still swap GUIDs among its own worktree's strands in `reed.json`, so a resume can bind one of its worktree's records to another of its worktree's panes;
a caller so placed acts within that worktree's scope (D4).

Rationale: a tent can rewrite its worktree's `.lym`, reed's state included, but not its kernel credentials or its place in a pane's process tree;
nor can it write the identity directory, since the launch and revival check refuses a tent that can write or redirect it (D7).
Whether `tenter-placeholders-state-probe`'s later probe of the whole per-user state directory makes the identity directory's own guard redundant is unverified.

### D3 — The request set is closed: start, list, end and relaunch

- `start`: start one shuttle run from a typed spec (D5).
- `list`: the strands in the caller's scope (D4), each with its full name, guid, starter, run directory and liveness,
  and the brokered runs in that scope, each with its run id, its gate kind or output files, and its recorded result (D5).
- `end`: end one strand in the caller's scope through shuttle's stop and `internal/runproc`, removing it as teardown does.
  An orch caller may also end every strand of a run it parents, removing the run's tmux session as teardown does;
  a task strand's `end` takes one strand it started.
- `relaunch`: start one strand in the caller's scope again, in one of a closed set of kinds whose lines lym composes:
  `replay`, the stored line through `shuttleengine.RevivalWrap`, as tender's resume and revive do;
  `account`, the account move, to an account the hub maps;
  `loom-resume`, loom's resume of a parked driver, from the run's own record.

No request pastes or types caller text, sends a key, captures a pane, sets a tmux option or carries a command line, an argv or an environment.
The only text a brokered run types is what shuttle and loom compose themselves, through shuttle's guarded sends (`PATTERN-reed-panes`), in a host runner (D5).
The broker resolves the target of an `end` or a `relaunch` from the target strand's identity record, never from `reed.json`:
an `end` acts only on the pane the record's binding names, once that pane's live pid on reed's server matches the record,
and a `relaunch` targets a strand whose record holds no binding, the held or unbound strand reed relaunches.
The broker hands reed the record's binding as the pane an `end` kills and as the previous pane a `relaunch` replaces, empty for the unbound strand a relaunch targets,
so neither the end's kill nor the launch's replaced-pane kill (`internal/reedengine/spawn.go:94-101`) reads `reed.json`'s `paneId`; reed binds the new pane.
A `paneId` in `reed.json` that differs from the record is logged and refuses nothing, so a task that edits `reed.json` cannot block its orch's `end`.
Every reed op loads `reed.json`, whose conflict repair can clear a binding (`internal/reedengine/reconcile.go:188-206`),
and its reconcile reaps a live pane no strand there names (`reconcile.go:96-103`);
reed's reconcile therefore also counts a pane as tracked when a live identity-record binding on its server names it, so the reap spares every pane a record binds.
Reed's resume plans its launches from `reed.json`'s bindings (`internal/reedengine/lifecycle.go:814-818`), so before it plans, reed restores a strand's `paneId` in its state from the strand's record
whenever the record's binding names a live pane on its server whose pid matches;
a strand a record binds live is then never relaunched over its own pane, nor its pane replaced, whatever `reed.json` said.
The broker refuses `start` and `relaunch` while the hub's `shuttle.tenting` is off, since a tented caller then lives only until the switch restart reaches it.
It also refuses them while the host runner finds no tenter, and a brokered launch or replay never takes the path that warns and runs without tenter;
that refusal's way forward is installing tenter on the PATH the dobby starts creel's daemon with and restarting the daemon from a host shell, or turning `shuttle.tenting` off.

Bound: a tented caller can start LLM provider sessions with a prompt it sends, end or relaunch strands, and read strand state, only within D4's scope.
It cannot type into, read the screen of, or run a command in any pane.
`reed.json`'s `paneId`, `cmd` and `Held` are inputs the tent can write.
An `end`'s pane and a relaunch's replaced pane come from the identity record's binding, a resume restores a record-bound strand's binding from its record, and the reconcile reap spares every pane a record binds;
`replay` replays a stored line the session could edit, but `shuttleengine.RevivalWrap` strips any tenter wrap it holds and wraps the whole line again from the switch, which is on, and the hub's policy.
What the tent's edits still reach stays within the target worktree's own session, since reed's kills read that session's panes alone
(`internal/reedengine/reconcile.go:34`, `internal/reedengine/spawn.go:161-167`, `internal/reedengine/strand.go:815-824`):
a cleared `Held` refuses a relaunch of the run's own strands (`internal/reedengine/hold.go:108-110`), and a cleared or rewritten `paneId` gets a pane no record binds reaped.
The way forward for a refused relaunch is removing the strand with `lym reed remove` from the host shell and starting it again; a reaped strand's next resume relaunches it.
The host runner's PATH is inherited from the daemon's starter, not the caller's;
with no tenter on it the broker refuses, so every step of a replayed line runs inside tenter.
Nothing caps how many strands a caller starts beyond shuttle's account-room wait, as today.

### D4 — A request acts only within the caller's scope

- A task strand lists the strands of its own slug;
  starts strands only in its own pair's worktree, recorded as their starter;
  and ends or relaunches only strands it started, by the identity record's starter.
- An orch strand lists, ends and relaunches the strands of its own worktree and of every run that worktree parents, as fabric's origin record names the run's parent worktree;
  it starts strands in its own worktree and, for a loom driver start, in the worktree of a run it parents.
- No caller starts a strand in the orch role, so no brokered start mints a strand with an orch's scope or an orch's mail authority.
- Every other caller, and any request naming a strand, worktree or run outside that scope, is refused with an error naming the scope rule.

Bound: fabric's origin record lies in the run's own `_lym`, which the run's tent can write and commit,
so a task can redirect which orch acts on its own run, and on no other run.

Rationale: the entry asks that each request is checked against the asking session's run and role;
a task strand's run is its slug, and the orch is the one role that acts on other runs' strands.

### D5 — A started or relaunched run is held by a detached host runner the daemon spawns

The `start` request is either an ungated typed spec or a named gated step, never a launch line, argv, shell, environment or working directory of the caller's choice.
An ungated spec carries these fields of `shuttleengine.Spec`, each within its bound, and no other:

- `Role`, which passes the role grammar and is not the orch role (D4); `Round`, `RowName`, `Segment` and `ConfigRole`, the agent config role, as names shuttle validates today.
- `ModelChoice`, the engine and the model, effort and version, and `PermissionMode`, provider vocabulary the engine validates, as `lym shuttle open` sets it today.
- `Prompt`, as text (see below), and `OutputFiles`, each inside the target worktree's pair.
- `PromptEngine`, `HandWrittenPrompt`, `Skills`, `SkipSkillLoadTurn`, `SkillLoadTimeout`, `Advisor`, `ContextCap`, `Interactive`, `QuietHold`, `APIErrorRetries`, `Timeout`, `DeadlineNotice`,
  `Unawaited`, `EndsWithSession`, `NoCarryOver`, `ForkSubagents`, `KeepPane`, `TranscriptCopied`, `DenyPublish` and `ReadOnly`, validated as shuttle validates them today.
- `Display`, limited to the target worktree's session.

The broker sets `Parent` itself, to the run's parent as today, never from the request.
It refuses an ungated spec that sets `NameOverride`, so reed names the strand from the checked role alone;
`ResumeSessionID` or `ResumeRunDir`, which a `start` never carries;
`ContextAfterCompaction`, `TurnHookCommand` or `RemoteControlName`, which only lym sets;
`AllowRawTmux`, `AwaitedShellPrefixes` or `Requires`.
`HoldDeferral` and a gate are Go values no request carries,
so a gated start names one of a closed set of kinds and its target, with a `loom-step`'s arbiter attempt number, and carries no spec field and no prompt.
A gated start whose kind and target match a brokered run still running, and for `loom-step` its attempt too, is answered with that run's id and starts nothing,
so a caller that exited at its cap and calls again joins the run it left.
The host runner runs that kind's own lym code for the target whole: it starts the agent, waits on it and judges its gate,
as the same code does today in a fresh process that reads the target's files.
The spec's fields, `Requires` and `AwaitedShellPrefixes` among them, the prompt, the gate's counters, `HoldDeferral` and the verdict then live in the runner.

- `webster`: webster's run of the target worktree, `websterengine.Run` (`internal/websterengine/runlevel.go:382`), which `lym webster run` already runs as a fresh process (`internal/webstercli/run.go:107`).
  For the spec and prompt it reads webster's state file, which records its batches and reads them back (`internal/websterengine/runlevel.go:558-563`, `internal/websterengine/partition.go:50-64`), the plan, the stencils, the config and the decision record (`runlevel.go:749-788`).
  Its gate, `NewVerifyGate`, reads the outcome file, the gate config, git and the state file (`internal/websterengine/verifygate.go:248`).
- `loom-step`: one `--until-stop` step of the target run with the arbiter attempt it consumes,
  which loom's driver runs today through `shedverbs.RunUntilStop` as a spawned `lym loom step` process (`internal/loomcli/drivewiring.go:422`, `internal/shedverbs/step.go:284-288`).
  Each row's call reads the run's files.
  A seat table's spec and prompt come from the row (`internal/seatengine/prompt.go:251-280`), and its gate from the row's `gates` config (`internal/shedrecipe/entries_gate.go:100-170`, resolved through `internal/loomcli/wiring.go:932`).
  Burler's review and fix are such seat tables (`internal/burlerengine/review.go:155`, `internal/burlerengine/fix.go:196`).
  Loom's master start through `runnerMasterStarter` (`internal/loomcli/cli.go:258-272`) is `websterengine.Run` under loom's deps, which read the origin record and `batcher.yaml` (`internal/loomcli/wiring.go:755-787`, `internal/loomshed/webster.go:106-115`).
- `loom-arbiter`: the arbiter of the target run's stop attempt (`internal/shedarbiter/call.go:376`),
  whose prompt comes from the attempt's files and whose gate reads the attempt's verdict file alone (`internal/shedarbiter/prompt.go:202-212`).
- `loom-driver`: loom's LLM driver start of the target run (`startLLMDriverArm`, `internal/loomcli/start.go:82`),
  which removes a dead driver strand under the bootstrap lock and starts the driver's spec with its `NameOverride` and `Requires` (`internal/loomcli/driverspec.go`).
  Its prompt reads the stencils, the run id and the run's watched marker (`internal/loomcli/driverprompt.go:58`), and it carries no gate.
  The runner returns once the driver's startup passes, as that start does today.

Loom's tackler starts with no gate and sets no field an ungated spec refuses (`internal/sheddriver/tackler.go:281`, `internal/sheddriver/tacklerprompt.go:121-136`), so it is an ungated `start`.
A standalone `lym burler run` reads a profile file its caller names (`internal/burlercli/run.go:168-177`), so inside a tent it is refused through D6,
as is a gated start of any other kind, such as seat's, weaver's or the dobby's agents'.
The broker refuses an ungated spec whose session is no LLM provider session.
The broker then sets the target worktree and the starter from D4 and D2 itself, and spawns, outside every tent, a detached `lym` runner whose argv it builds from those values alone,
logged through `internal/logger`, its path resolved through `selfexec.LymBinary`, reaped with `proc.Reap`,
and registered with `runproc.ChildRecord` under the target run's slug, under the beam's slug for a beam orch's own worktree, or under `runproc.HubOwner` for the prime's.
The prompt travels as text in the request, read by the client inside its tent, so the broker opens no file a caller names.
Creel's request line, holding the JSON-escaped prompt with the rest of the request, is capped at `maxRequestBytes`, 1 MiB (`internal/creelengine/protocol.go:63`),
and the daemon refuses a longer line (`internal/creelengine/server.go:268`).
Each brokered run has a directory of its own under the broker run directory, a named `internal/lymdirs` directory (new) under the per-user lym state directory, which D7 guards.
The broker writes the prompt there and passes the runner that path, never the prompt in argv, since Linux caps one argv string at 128 KiB.
That runner drives the whole run: the launch, which shuttle composes and wraps in tenter with D7's check, the prompt, the guarded sends of the run loop, the gate and the stop.
Before an ungated start it runs shuttle's attach probe for the spec's output-file set, superseded-strand removal included (`internal/shuttleengine/attach.go:200-205`),
and joins a live run that matches instead of starting one; a gated kind's code runs its own probes as it does in-process.
A `relaunch` runs in such a runner too.
Once the run ends, the runner records its result in its broker run directory: the outcome, the gate verdict, and for a gated kind what the kind's code answers its caller, such as a loom step's envelope.
Shuttle's run record holds no gate verdict today, and a done run's directory is removed (`internal/shuttleengine/rundir.go:99-209`, `internal/shuttleengine/wait.go:2068-2076` and `:2135-2145`),
so the result lives in the broker run directory, outside every tent.
The broker answers at once with the run's id and its shuttle run directory under the target's `.lym`.
The tented verb joins the run: it finds it by its run id, or by its output-file set as attach does, from `list`,
and takes it as finished only once `list` answers its recorded result, from which it reads the outcome.
`list` answers a brokered run whose runner, by its `runproc` record, is gone with no result recorded as ended with no result;
the join then fails naming the run, and the way forward is starting it again.
Once its keep-warm cap passes it exits naming the run, which a later call joins by its id.

Bound: the runner reads no file the request names; it only tests whether an output file exists, as shuttle's done check does.
The runner writes the run directory under the target worktree's `.lym`, as a host-started batten run does today;
the tent can replace that `.lym` path with a link, so the runner's writes there follow a path the tent controls.
The prompt and the result lie in the broker run directory, which no tent can write (D7), so a tent can neither swap another caller's prompt nor forge a run's verdict.

Rationale: a run outlives a creel daemon restart on a binary replace only if the daemon does not hold it;
the run loop's sends then happen in a host process lym composed, never in the tent.

### D8 — Without tenting, nothing changes

Outside a tent no verb asks the broker, and every verb reaches reed in-process as today; with `shuttle.tenting` off, no check of D7 runs.
A session started tented keeps its tent mark until the switch restart reaches it, so once the switch is off it still asks the broker,
and has `start` and `relaunch` refused (D3) until its restart; the refusal names that restart, or the host shell, as the way forward.

### D9 — File creel's mail placement gap as a note

The run files one note in the `closed-area` project:
creel places a mail sender through the strand name in `reed.json`, which a tented session can rewrite to post as another strand, an orch's included;
the note proposes placing mail senders through D2's identity record.

Rationale: the gap is the same one D2 closes for the broker, but mail placement is outside this entry, and only the operator makes a task of it.

### Added after Discussion (parent, 2026-12-11): loom-resume targets the live parked driver

Decision: Keep loom-resume and exempt it from the no-binding rule: card 6's Decide admits a loom-resume whose target is the run's driver strand and whose record binds a live pane with the matching pid; card 8 drops ReplayHeldStrand and runs lym loom resume's own checks (driver live, park marker present, no unfinished merge) before resumeParkedDriver types loom's composed line through shuttle's guarded send. The Shared Decision on relaunch targets and card 6's TestDecide row are rewritten to match.

Rationale: A tented orch resumes parked runs as routine work; dropping the kind would leave it no way to do so from inside a tent. The exemption stays narrow: one kind, the run's own driver strand, a live pid match, loom's own checks and only loom-composed text.

### Added after Discussion (parent, 2026-12-11): Identity records lie per anchor

Decision: Identity records lie per anchor under lymdirs.ReedIdentityDirName, and the broker's scan filters them by Socket (internal/reedengine/identity.go:62-72), not one directory per socket key.

Rationale: This is how strand-identity-tent-check landed them; the per-socket wording in D2 predates that code, and filtering by Socket gives the same placement.

### Added after Discussion (parent, 2026-12-11): No-tenter refusal names the lym binary

Decision: The no-tenter refusal names the running lym binary's path, since tenting.Look() answers that binary (internal/tenting/tenting.go:299-317), not a tenter install on PATH.

Rationale: lym carries tenter in-process, so the binary is what the operator must fix; naming a PATH install would point at something lym never runs.

### Added after Discussion (parent, 2026-12-11): Guards exempt the broker's spec forwarder by file

Decision: The prompt-engine guard and the launch-spec parity guard each exempt internal/loomcli/brokerrun.go by name, as a forwarder of a caller's typed spec. handWrittenDirectory stays internal/shuttlecli, and no other loomcli file is exempt. Card 8 makes both guard edits.

Rationale: shuttleSpecOf copies a spec a caller produced and D5 lets that spec carry HandWrittenPrompt; it produces no spec itself. Exempting the whole loomcli directory would loosen both repo-wide rules for every loomcli file.

## Constraints

- Landlock ABI 9 controls a pathname unix socket connect: tenter's ruleset handles `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` and tenter needs ABI 9 for its landlock layer (tenter repository, internal/landlock/ruleset.go and internal/landlock/kernel.go, `minimumLandlockABI = 9`).
  lym's trial measured it on Linux 7.3, ABI 11, with tmux 3.6: a sibling domain with no grant on the socket fails `error connecting to <socket> (Permission denied)`, and one granted the socket's directory reaches the server (`docs/research/platform/landlock-trials-2026-12.md`, section 3).
- tenter's `write` access grants every right but executing and connecting, so making a socket and removing a file among them, and its `socket` access grants making a socket and removing a file alone (tenter repository, internal/grants/grants.go, `grantAccess`).
- tenter gives a grant on a path that does not exist nothing (tenter repository, internal/grants/resolve.go).
- lym's shell probe tests a directory by making a regular file in it (`internal/tenting/tenting.go`, `probeScript`), and a POSIX shell cannot open a unix socket, so D7's connect and bind checks run in a hidden `lym` verb.
- tenter goes on without a layer the machine lacks unless the grants file says `required: true` (tenter repository, cli/doc.go), so on a machine without Landlock ABI 9 a tent can connect to the canary; D7 then refuses.
- tenter's read-only mounts do not stop a connect: the kernel refuses a write with `EROFS` only on a regular file, directory or symlink (Linux fs/namei.c, `inode_permission`), so the socket grant is the one barrier.
- tenter starts each program in its own PID namespace (tenter repository, cli/doc.go).
  The kernel reports `SO_PEERCRED`'s pid in the reading process's PID namespace (Linux net/core/sock.c, `cred_to_ucred` through `pid_vnr`), so creel's daemon, in the host's namespace, reads a tented peer's host pid and finds its pane.
- `PATTERN-lym-files`: D2's identity record and D5's broker run directory are per-worktree state kept under the per-user lym state directory, the same departure `reed-replay-rewr-followup-f23a98` took for launch scripts, which `pattern-lym-files-confined-state` amends the entry to admit; until then the change carries the same Pattern-Departure trailer.
- `PATTERN-daemon-wakeups`: a tented verb's wait on a brokered run and its connect retry take their cap from the keep-warm resolver.

## Auto-mode assumptions

D1, D4, D5 (its gate kinds and its broker run directory included) and D7's canary are auto-picks; the support log's question ledger holds each.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - N3 (class decision, severity LOW, open in rounds 2)
  - guard-widenings-no-loosened-check-trailer (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- A broad test of `internal/strandbroker` (new), at the lowest tier with no tmux, holds the rules of D3, D4 and D5 over a table of callers and requests:
  a task strand starts, lists, ends and relaunches within its slug and the strands it started, and is refused another slug's strand, a strand it did not start and a worktree outside its pair;
  an orch acts on the strands of a run it parents and is refused one it does not;
  a start in the orch role, a caller with no identity record, a program sender, a start spec with an output file outside the target pair or no provider session, and a `start` or `relaunch` with the switch off are refused;
  a `start` that sets `NameOverride`, `Parent` or `ResumeRunDir`, and a gated start of a kind D5 does not name, are refused;
  a gated `loom-driver` start of a run an orch parents is served, and the same start from a task strand of another slug is refused;
  a `start` and a `replay` with the switch on and no tenter found are refused;
  a `relaunch` of each kind, `replay`, `account` and `loom-resume`, of a held strand is served within scope;
  an `end` whose target's `reed.json` `paneId` differs from its identity record's binding acts on the record's pane.
- A test of the dobby tick, at the lowest tier that holds the dobby's tests, holds D1's restart: with tenting on and no creel daemon answering, a tick starts one.
- An existing test outside a tent still passes unchanged, holding D8: no change is made to the in-process reed path a verb takes with `LYM_TENTED` unset.
- Review: the package docs of `internal/creelengine`, `internal/creelcli` and `internal/strandbroker` (new) state the broker verbs, the caller placement and the scope rules of D1 to D4, and `internal/lymdirs` names D2's identity directory and D5's broker run directory.
- Review: the board holds a note in the `closed-area` project naming creel's mail placement through `reed.json` (D9).

## Rulings

<!-- lym:ruling arbiter-r1-31f704 -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run strand-broker-daemon: Keep both exemptions of internal/loomcli/brokerrun.go (handWrittenForwarder in internal/shuttleengine/promptengine_enforcement_test.go, TestPromptEngineRule; skippedPlaces in internal/shuttleparity/producers_test.go, TestLaunchSpecLiterals_AreListed), as the record's parent entry on guards exempting the broker's spec forwarder asks. The fixer adds a new commit, with no code change if need be and never a history rewrite, that carries one Loosened-Check trailer for each of the two tests. Each trailer names the brokerrun.go exemption and states as its cause that shuttleSpecOf in brokerrun.go copies a spec its caller produced, field by field, and builds none.
<!-- /lym:ruling arbiter-r1-31f704 -->

<!-- lym:ruling arbiter-r1-2178dd -->
- Ruled by arbiter on 2026-12-11, on finding F8, at round 1 at Code-Bouncer of run strand-broker-daemon: Accept the Pattern-Departure trailers on 80e9816a and 628974f1 as harmless. The record's Constraints asked for them, and removing them would mean rewriting history. No fixer work.
<!-- /lym:ruling arbiter-r1-2178dd -->

<!-- lym:ruling arbiter-r2-7ab4be -->
- Ruled by arbiter on 2026-12-11, on finding N3, at round 2 at Code-Bouncer of run strand-broker-daemon: Accept the Pattern-Departure trailers on 80e9816a and 628974f1 as harmless, as ruling arbiter-r1-2178dd did. The record's PATTERN-lym-files constraint asked for them, and removing them would need a history rewrite, so they stay and leave no work.
<!-- /lym:ruling arbiter-r2-7ab4be -->
