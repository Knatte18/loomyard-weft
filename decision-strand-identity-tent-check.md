## Goal

Write reed's strand identity records and refuse a tent that can reach a tmux socket or lym's guarded state

Takes: D7 whole; D2's record steps: reed writes the record at add (`addStrandLocked`, strand.go:383), creates none at resume, replay or relaunch, and removes it with the strand beside `removeLaunchScripts` (`removeStrandLocked`, strand.go:472-507, and the dead-name reclaim at strand.go:427), filed as `<socket key>/<guid>` under a new `internal/lymdirs` directory beside `ReedLaunchDirName` under `standalonestate.UserStateDir()`, written by atomic rename under `withOpLock` (lock.go:222); it sets the binding in `launchStrandLocked` (spawn.go:84-100), which every add, resume, replay and relaunch reaches, only on a record whose worktree is its engine's anchor and whose socket is its own server; it clears the binding where reconcile clears a gone pane (reconcile.go:274-280), in `killStrandPanes` (strand.go:811), at a hold (`EndStrandProcess`, hold.go:53) and at a server rebirth (`clearAllPaneBindings`, reconcile.go:161), and `clearConflictingPaneBindings` (reconcile.go:188) leaves the record as it is; `panebin_enforcement_test.go` names a new bind site if one is added. D5's one step here: the broker run directory, a new `internal/lymdirs` name under the per-user lym state directory. D8's step here: with `shuttle.tenting` off no D7 check runs. shuttleengine must not import hubgeom (hubgeom imports shuttleengine), so creel's hub socket directory is composed from `creelengine.SocketDirName` and `lymdirs.CreelSocketRootName`; the tmux socket directories come from exported helpers over `internal/reedengine/socketfile.go`; the connect and bind probe is a hidden `lym` verb in reedcli, run under the same confinement through tenting's check beside `probeScript`; `RevivalWrap`'s signature stays, so reedcli, battencli and areacli need no edit. `pattern-lym-files-confined-state` landed in 71a086ae8, so the record's constraint that the change carries a Pattern-Departure trailer no longer applies.
Delivers: a strand identity record per strand added from now on, with its pane binding kept by reed; the identity and broker run directories named in `internal/lymdirs` with its package doc naming both; `guardedPaths` holding both, the two tmux socket directories, reed's socket directory and creel's hub socket directory; the canary sockets, the socket listing and the hidden connect and bind probe at every launch, revival and code-run confinement resolved outside a tent, with revival and code-run checks passing the guarded paths they compute; the refusal naming the path or socket and the `_tenter/` grant to narrow; no canary for a confinement resolved inside a tent.
Exports: the identity record writer and binding setter, whose production callers are reedengine's add, launch, reconcile, hold and remove paths in this part; the identity and broker run directory names in `internal/lymdirs`, whose production caller is shuttleengine's `guardedPaths` in this part and reedengine's record writer for the first; exported tmux socket directory resolvers in reedengine, whose production caller is shuttleengine's check start in this part; the hidden probe verb, whose production caller is the check start through tenting in this part.

## Scope

The part changes these packages:

- internal/reedengine (about 520 changed lines)
- internal/lymdirs (about 20 changed lines)
- internal/shuttleengine (about 230 changed lines)
- internal/tenting (about 140 changed lines)
- internal/reedcli (about 130 changed lines)

## Decisions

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

## Acceptance criteria

- A test in the tier the existing tenter check-start tests run in holds D7:
  a policy granting `tmux-<uid>` under a test `TMUX_TMPDIR` is refused naming that directory, for a launch, a replayed line and a code-run confinement resolved outside a tent alike, and the same policy without that grant starts;
  a replayed line under a policy with a write grant over D2's identity directory is refused;
  a policy granting one existing socket file in the test `tmux-<uid>` is refused naming it;
  with the tent mark set, the code-run confinement makes no canary;
  a policy with a write grant over D2's identity directory or D5's broker run directory is refused naming it.
- An existing test outside a tent still passes unchanged, holding D8: no change is made to the in-process reed path a verb takes with `LYM_TENTED` unset.
