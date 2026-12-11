# Route the verbs that need reed's tmux server through a lym daemon outside the tent

## Goal

A tented session, and code lym runs in a tent, reaches no socket in the tmux socket directories D7 checks or in reed's socket directory (D7).
Every lym verb a tented session runs that needs reed's tmux server asks creel's daemon instead,
which runs outside every tent, places the asking process by the kernel and by records no tent can write,
and serves a closed set of strand requests checked against the caller's run and role.
No request types caller text into a pane, sends a key or hands over a command line, so no request reaches a pane shell that runs outside every tent.

## Scope

In:

- A strand broker served by creel's daemon: its request set, its caller placement and its scope rules.
- A strand identity record, written by reed outside every tent's grants, that the broker places callers by.
- Routing every reed call a lym verb makes from inside a tent through the broker (D6), the entry's named verbs included:
  `lym shuttle await-forks`, `shuttle run`, `agent` and `open`, served by ungated `start`;
  webster's run, loom's steps, loom's arbiter and loom's LLM driver start, served by D5's named gate kinds;
  loom's tackler, served by ungated `start`;
  burler inside a loom step, served by the `loom-step` kind;
  and `lym gate test` handing a red verdict to a fixer (`internal/gatecli/detachfixer.go`).
- Refusing, with the host shell as the way forward, a verb inside a tent whose reed work has no broker request,
  a gated start of a kind D5 does not name, such as seat's, weaver's and the dobby's agents', and a standalone `lym burler run`, included.
- The dobby keeping creel's daemon up while tenting is on.
- Refusing a session launch, revival or code-run confinement whose tent can connect to a socket in the user's tmux socket directories or reach reed's socket (D7).
- Adding D2's identity directory, D5's broker run directory, the tmux socket directories, reed's socket directory and creel's hub socket directory to the paths a tent must not write or redirect (`guardedPaths` in `internal/shuttleengine/tenter.go`).
- A new PATTERN entry for the broker, and a board note on creel's mail placement.

Out:

- Writing or changing any hub's `_tenter/` policy: lym writes no policy, and the operator fixes a policy the new check refuses.
- The area supervisor's host exits, which stay supervisor verbs (`PATTERN-closed-area`).
- Creel's mail delivery and mail sender placement, which stay as they are; D9 files the placement gap as a note.
- The launch-script window (`reed-replay-rewr-followup-f23a98`) and the placeholders and per-user state probe (`tenter-placeholders-state-probe`).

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

### D6 — A verb chooses its reed path once, by the tent mark

Each verb that reaches reed takes its reed access through one seam.
Inside a tent (`tenting.Inside`), the seam is the broker client of D3, and the verb never resolves a tmux socket (`internal/reedengine/socketfile.go`).
Creel's own client verbs make no reed read inside a tent: creel's daemon resolves a post's recipient and liveness itself.
Inside a tent, each of shuttle's attach entry points, `Attach`, `AttachIfLive`, `AttachIfLiveGated`, `AttachGated` and `ProbeGated`, becomes D5's join,
which finds the run by its output-file set from `list` and reads its outcome only from the result the host runner records;
a gated kind's caller joins its own brokered run by its id, and a tented verb never drives a run loop the host runner holds.
A verb whose reed work no broker request covers, such as attaching, arranging windows or following clients, refuses inside a tent and names the host shell as the way forward.
Outside a tent, the seam is today's in-process reed engine, unchanged.

Bound: the tent mark is an environment variable a tented process can clear;
a process that clears it reaches for a socket directly and fails on the grant D7 refuses, so the mark chooses a path and never grants one.

### D7 — A tent that can reach the user's tmux sockets or reed's socket is refused

The launch and revival check adds to the paths a tented session must not write or redirect, through `guardedPaths` in `internal/shuttleengine/tenter.go`:
D2's identity directory, D5's broker run directory, both tmux socket directories below, reed's socket directory and creel's hub socket directory,
so no tent can remove and rebind a socket there, forge an identity record, or swap a brokered run's prompt or result.

Every check start lym makes outside a tent runs the guarded-path probe and the connect and bind check below, whatever its caller:
`launchWithTenter`'s `checkSessionStart` for every launch, the host runner's and a host verb's such as loom's driver start, an orch's start or the dobby's agents' alike;
`revivalLine`'s check start for every revival through `shuttleengine.RevivalWrap`, which `internal/reedcli`, `internal/battencli` and `internal/areacli` call,
passing, where it passes none today (`internal/shuttleengine/tenter.go:182`), the guarded paths a revival computes itself:
lym's install directory, Bolt's config directories, the gate's prebuilt binaries, the git program paths of the worktree and of Bolt, and the directories this decision adds;
and `codeRunConfinement`'s check start (`shuttleengine.CodeRunConfinement`) for a confinement resolved outside a tent, which passes them likewise (`tenter.go:90`).
The process outside the tent creates a listening canary socket in each of the user's tmux socket directories:
`tmux-<uid>` under `$TMUX_TMPDIR` as lym's process sees it, and `/tmp/tmux-<uid>`, creating a missing directory with mode 0700 as tmux does,
and one in the directory of reed's server socket;
it also lists the sockets present in each of those directories at the check.
The probe inside the tent connects to each canary, to each socket listed and to reed's own server socket path as reed's geometry resolves it,
and binds a socket in each directory the first paragraph guards, creel's hub socket directory and D2's identity directory included,
since tenter's `socket` access grants making a socket and removing a file without making a regular file, which the shell probe's file test misses.
It runs as a hidden `lym` verb under the same confinement, since the shell probe cannot open a unix socket;
`lym` is runnable inside the tent, since tented sessions run lym verbs there.
A tent that connects to a canary, a listed socket or reed's socket, or binds a socket in one of those directories, is refused like a tent that can write a guarded path,
naming the path or socket and, as the way forward, narrowing the hub's `_tenter/` grant that reaches it, since a read-only listing does not stop a connect;
a code-run confinement refused this way runs no code, as today's refusals do.
A code-run confinement resolved inside a tent (`tenting.Inside`), such as `lym gate test`'s, makes no canary.

Bound: a directory-level grant is caught whatever sockets the directory holds, every hub's and the user's default server's included.
A grant on one socket file present at the check, reed's, the user's default server's or another hub's, is caught by the connect to it;
a grant on one that does not exist at the check grants nothing, since tenter gives a path that does not exist no grant.
A code-run confinement inside a tent reaches no more than the outer tent, whose launch already passed the check.
A revival does not check the provider account's files a launch guards, since only the engine's `Prepare` names them and the run record's copy lies in the tent-writable run directory.
A tmux server of the user's under an arbitrary `-S` path outside the checked directories,
or under a `TMUX_TMPDIR` lym's process does not see (`internal/reedengine/socketfile.go:15-25`), is not covered.
A session started before this lands keeps its tent's reach until it is launched or replayed again.

Rationale: lym writes no policy, so only a check holds the goal on every hub.
The kernel facts below make a granted socket file or directory the way in, besides a write or socket grant on a socket directory, which lets a tent replace a socket there;
the guarded directories and the connect and bind checks cover each.

### D8 — Without tenting, nothing changes

Outside a tent no verb asks the broker, and every verb reaches reed in-process as today; with `shuttle.tenting` off, no check of D7 runs.
A session started tented keeps its tent mark until the switch restart reaches it, so once the switch is off it still asks the broker,
and has `start` and `relaunch` refused (D3) until its restart; the refusal names that restart, or the host shell, as the way forward.

### D9 — File creel's mail placement gap as a note

The run files one note in the `closed-area` project:
creel places a mail sender through the strand name in `reed.json`, which a tented session can rewrite to post as another strand, an orch's included;
the note proposes placing mail senders through D2's identity record.

Rationale: the gap is the same one D2 closes for the broker, but mail placement is outside this entry, and only the operator makes a task of it.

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

- A hub whose `_tenter/` grants a tmux socket directory, such as a policy granting `/tmp` while `TMUX_TMPDIR` is unset, has every tented launch, every replay at the next reed start and every confined gate run refused once D7 lands, until the operator narrows the policy from a host shell;
  so has a policy whose write grant reaches D2's identity directory or D5's broker run directory under the per-user lym state directory.
  `tenter-placeholders-state-probe` gives each session its own `TMPDIR`, which lets a policy drop `/tmp`.
- D1 needs no grant beyond creel's mail socket, but whether a hub's policy grants that socket is the hub's; `tenter-placeholders-state-probe` adds the `lym_temp` and `creel_dir` placeholders that let a policy name it.
  A policy that grants a write or socket access over creel's hub socket directory to reach that socket is refused by D7;
  a `connect` grant over that directory reaches the socket, survives the daemon making its socket anew, and passes D7.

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
- A tmux-tier test over a hermetic reed server and creel daemon (`tmuxkit.Main`) holds D1, D2, D3's relaunch, D5 and D6 end to end.
  The daemon and the runner it spawns see the hermetic server's `TMUX_TMPDIR`;
  the caller, a process in a task strand's pane tree with `LYM_TENTED` set, sees `TMUX_TMPDIR` pointing at an empty directory.
  The caller starts a run through the broker with its prompt as text;
  the strand appears with the caller as its starter and its run's parent unchanged, its runner is a host process registered under the run's slug, and the caller's own `list` sees it.
  The caller's wait passes its cap, and a later call joins the run by its id.
  A gated run whose output files exist while its gate fails is not taken as done by the tented caller, which reads the failed verdict from `list`.
  The caller edits its child's stored `cmd` in `reed.json` and asks for a `replay`; the replayed pane line opens with the tenter wrap.
  A process in another slug's pane tree whose `reed.json` record and `LYM_STRAND_NAME` both name the first strand neither lists nor ends it;
  it also rewrites its own child's `paneId` to another strand's pane, and the brokered end of its child leaves that other pane alive.
  A process in a task's pane tree rewrites a strand GUID in its `reed.json` to another worktree's strand's GUID, a resume runs, and the process is still not placed as that strand.
  It clears a sibling strand's `paneId` in `reed.json`, a resume and a brokered start run, and the sibling's pane stays alive and bound.
  A gated run whose runner is killed before it records a result is answered by `list` as ended with no result, and the tented join fails naming it.
  Creel's client, posting from the caller, makes no reed read.
- A test of the dobby tick, at the lowest tier that holds the dobby's tests, holds D1's restart: with tenting on and no creel daemon answering, a tick starts one.
- A test in the tier the existing tenter check-start tests run in holds D7:
  a policy granting `tmux-<uid>` under a test `TMUX_TMPDIR` is refused naming that directory, for a launch, a replayed line and a code-run confinement resolved outside a tent alike, and the same policy without that grant starts;
  a replayed line under a policy with a write grant over D2's identity directory is refused;
  a policy granting one existing socket file in the test `tmux-<uid>` is refused naming it;
  with the tent mark set, the code-run confinement makes no canary;
  a policy with a write grant over D2's identity directory or D5's broker run directory is refused naming it.
- An existing test outside a tent still passes unchanged, holding D8: no change is made to the in-process reed path a verb takes with `LYM_TENTED` unset.
- Review: a verb with no broker request refuses inside a tent, naming the host shell (D6).
- Review: the package docs of `internal/creelengine`, `internal/creelcli` and `internal/strandbroker` (new) state the broker verbs, the caller placement and the scope rules of D1 to D4, and `internal/lymdirs` names D2's identity directory and D5's broker run directory.
- Review: the creel and reed rows of `docs/overview.md` state that a tented verb reaches reed only through creel's daemon (D6), and that a tent that can reach the user's tmux sockets or reed's socket is refused (D7).
- Review: the board holds a note in the `closed-area` project naming creel's mail placement through `reed.json` (D9).

## PATTERN changes

- `PATTERN-strand-broker` — adds: Reaching reed's tmux server from a tent: via creel daemon's strand broker, for the caller its pane's identity record names; start, list, end or relaunch in scope; no caller text, keys or command line; a tent reaching a tmux socket or writing its guard directories is refused. (test)

## Notes for the plan writer

- `lym shuttle await-forks` reads its own transcript; its one reed call resolves the caller's strand guid, which `list` answers.
- Creel's protocol verbs and their dispatch are in `internal/creelengine/protocol.go`; the shuttle side's reed surface is `shuttleengine.ReedOps`.
