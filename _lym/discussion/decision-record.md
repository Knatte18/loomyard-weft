## Goal

Route every reed call a tented lym verb makes through creel's strand broker

Takes: the broker verbs, request and result shapes, and host runner strand-broker-daemon lands. D6 whole: one reed-access seam, built in shuttleengines where callers now build `reedengine.New` and `shuttleengine.NewRunner` inline (shuttlecli/cli.go:144, gatecli/cardfixer.go:143, burlercli/wiring.go:143 and 210, weavercli/wiring.go:47, webstercli/wiring.go:201 and 336, loomcli/looparm.go:212, battencli/drive.go:569 and cancelcmd.go:595), choosing the broker client inside a tent (`tenting.Inside`, tenting.go:255) and today's engine outside; `Attach`, `AttachIfLive`, `AttachIfLiveGated`, `AttachGated` and `ProbeGated` (attach.go:42-80) becoming D5's join inside a tent; the Scope's verbs served: `lym shuttle await-forks` (its one reed call answered by `list`), `run`, `agent` and `open` and loom's tackler by ungated `start`, webster's run, loom's steps, arbiter and LLM driver start by their gated kinds, burler inside a loom step by `loom-step`, and `lym gate test`'s fixer handoff (gatecli/detachfixer.go); refusals naming the host shell for seat's, weaver's and the dobby's agents' gated starts, a standalone `lym burler run`, and reedcli's, areacli's and orchcli's attach, window and follow verbs; creel's client making no reed read inside a tent, `post --parent`'s `orchroute.Live` read included. D1's step here: a tented verb retries an absent or old daemon under its keep-warm cap, then fails naming the dobby and the host shell's creel start. D3's step here: the broker client in creelengine's client. D5's steps here: the tented verb joins by run id or output-file set from `list`, takes a run as finished only on its recorded result, exits at its keep-warm cap naming the run, and fails naming a run `list` answers as ended with no result. D8's step here: outside a tent every verb reaches reed in-process as today. The tmux-tier test runs under `tmuxkit.Main`; the docs and PATTERN-strand-broker on the whole split land here.
Delivers: every lym verb a tented session runs reaching reed only through creel's broker or refusing with the host shell as the way forward; the tented join and its keep-warm waits; the tmux-tier test; the creel and reed rows of `docs/overview.md`; PATTERN-strand-broker in PATTERN.md with its background file.
Exports: the shuttleengines reed-access seam, whose production callers are every caller package listed in this part; creelengine's broker client calls, whose production caller is that seam in this part; the tented join, whose production callers are shuttleengine's attach entry points in this part.

## Scope

The part changes these packages:

- internal/shuttleengine (about 520 changed lines)
- internal/shuttleengines (about 100 changed lines)
- internal/creelengine (about 150 changed lines)
- internal/creelcli (about 60 changed lines)
- internal/orchroute (about 40 changed lines)
- internal/shuttlecli (about 110 changed lines)
- internal/webstercli (about 60 changed lines)
- internal/loomcli (about 140 changed lines)
- internal/shedarbiter (about 40 changed lines)
- internal/sheddriver (about 40 changed lines)
- internal/shedadapters (about 40 changed lines)
- internal/seatengine (about 50 changed lines)
- internal/burlercli (about 50 changed lines)
- internal/weavercli (about 40 changed lines)
- internal/weaverengine (about 30 changed lines)
- internal/gatecli (about 60 changed lines)
- internal/battencli (about 90 changed lines)
- internal/reedcli (about 50 changed lines)
- internal/areacli (about 25 changed lines)
- internal/orchcli (about 30 changed lines)
- internal/strandbroker (about 450 changed lines)
- docs (about 50 changed lines)
- pattern (about 60 changed lines)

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

### D8 — Without tenting, nothing changes

Outside a tent no verb asks the broker, and every verb reaches reed in-process as today; with `shuttle.tenting` off, no check of D7 runs.
A session started tented keeps its tent mark until the switch restart reaches it, so once the switch is off it still asks the broker,
and has `start` and `relaunch` refused (D3) until its restart; the refusal names that restart, or the host shell, as the way forward.

### Added after Discussion (parent, 2026-12-11): Tented list, status and remove go through the broker

Decision: Card 10 does not refuse lym reed list, status and remove, nor lym orch status and stop, inside a tent. A card routes them through shuttleengines.Access: they answer from the brokered Reed's list and send end through the brokered runner. Only verbs whose reed work no broker request covers are refused.

Rationale: D6 and the Scope license refusing only the attach, window and follow verbs. The orch stencil, row notices, creel's way forward and help texts send tented agents to these verbs, so refusing them would point those texts at refusals.

### Added after Discussion (parent, 2026-12-11): Brokered attach joins only running runs

Decision: Card 2 keeps running-only matching in runningMatch and attachBrokered. A finished brokered run is reached only through lym shuttle join <id>.

Rationale: The overview's Shared Decision on joining a run already states running-only matching. Harvesting a finished run needs a consumed mark the broker does not record, which is new scope for the broker task.

### Added after Discussion (ahead-align, 2026-12-11): Card 3 writes the run strand where the landed runner starts and lists runs

Decision: Card 3 (strandbroker-client) edits `internal/loomcli#loomCLI.runBrokeredUngatedStart` in place of `loomCLI.runBrokered`, and `internal/strandbroker#Handler.brokeredRuns` in place of `Handler.facts`. `runBrokeredUngatedStart` probes with `ProbeGated(spec, nil)` in place of `Attach`, and starts with `StartGated(spec, nil)` in place of `Run` when no live run matches; either way it writes the strand of the handle it holds with `WriteRunStrand`, then waits the handle and records the result as it does now. `brokeredRuns` fills `BrokeredRun.Strand` from `ReadRunStrand` beside the request and result it reads per run. `Client.List` maps a run's `Ended` from the listing's `EndedNoResult`, and the result's `GateVerdict` onto shuttle's `*GateOutcome`: `pass` to `Passed` true, `fail` to `Passed` false, empty to nil. The test's `List` row builds its ended run with `EndedNoResult` set and its finished run with a `fail` verdict. Cards: strandbroker-client.

Rationale: strand-broker-daemon (7cca621) dispatches an ungated start from `runBrokered` to `runBrokeredUngatedStart`, which calls `Runner.Attach` and then `Runner.Run`, both of which wait and hand back no `*Run` whose strand could be written before the run ends. `Handler.facts` reads the runs through `Handler.brokeredRuns`, which is where each run's request and result are read. The landed `ListedRun` already carries `EndedNoResult`, and `RunResult.GateVerdict` is the string `pass` or `fail`, not a gate outcome.

### Added after Discussion (ahead-align, 2026-12-11): Card 7 decodes the webster answer's snake_case keys

Decision: Card 7 (webster-through-broker): `runCmd`'s tented branch decodes the webster kind's answer as its four keys `outcome`, `stuck_reason`, `batches_done` and `summary_title`, not as `websterengine.RunResult`, and writes those four in its envelope. The tented envelope leaves out `fabricCommitted` and `warnings`, which the recorded answer does not carry. The branch sits ahead of the call of `c.runAndSync`, where the in-process run now goes. Cards: webster-through-broker.

Rationale: strand-broker-daemon (7cca621) records webster's answer in `runBrokeredWebster` as a map with those snake_case keys. `websterengine.RunResult` declares no JSON tags, so decoding the answer into it would lose `StuckReason`, `BatchesDone` and `SummaryTitle`. The host runs `webstercli.RunAndSync`, which drops the fabric commit flag and records no warnings, and the landed `runCmd` now runs through `runAndSync`.

### Added after Discussion (ahead-align, 2026-12-11): Card 8's tented start answers a live driver as joined

Decision: Card 8 (loom-through-broker): `tentedStart` takes a done result whose answer holds `joined` true as a start that started nothing. It answers true, and `startCmd`'s success envelope carries `joined` and the answer's `driver_guid`, with `lym loom resume` as the way forward for a driver that waits parked. The card's text that the host runner refuses a live driver as a join is replaced by this. Cards: loom-through-broker.

Rationale: strand-broker-daemon (7cca621) has `runBrokeredLoomDriver` answer a live driver strand with outcome done and the answer `{"joined": true, "driver_guid": <guid>}`, refusing nothing. A fresh driver start answers outcome done with only its shuttle run directory.

### Added after Discussion (ahead-align, 2026-12-11): Card 8's tented arbiter settles no rulings again

Decision: Card 8 (loom-through-broker) also edits `internal/shedarbiter#Call.DeferredNote` and `internal/shedarbiter#Call.SettleRulings`: when `Deps.Brokered` is set, both answer no note and no error, so the tented `arbiterVerb` files no board note. `Deps.Brokered` decodes the answer, the arbiter verb's `ok` envelope, whose keys match `loomengine.ArbiterEnvelope`'s JSON tags. `TestCall_SpawnPath`'s brokered case also asserts that `SettleRulings` and `DeferredNote` answer no note. Cards: loom-through-broker.

Rationale: strand-broker-daemon (7cca621) runs the `loom-arbiter` kind through `arbiterVerb` on the host, which on a resume verdict reads the deferred-findings note, settles the rulings and files their notes before it writes the envelope it records. The tented `arbiterVerb` runs the same resume tail over the brokered envelope, so without this it would file the deferred-findings note a second time.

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
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - brokered-handle-rundir-is-runs-root (class design, severity MEDIUM, open in rounds 1)
  - failed-tented-step-exits-zero (class design, severity MEDIUM, open in rounds 1)
  - host-runner-waits-on-unawaited-session (class design, severity MEDIUM, open in rounds 1)
  - no-output-start-joins-another-session (class design, severity MEDIUM, open in rounds 1)
  - not-ready-brokered-start-loses-outcome (class design, severity MEDIUM, open in rounds 1)
  - tented-resume-drops-why (class design, severity MEDIUM, open in rounds 1)
  - tmux-test-gated-step-never-reaches-broker (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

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
- An existing test outside a tent still passes unchanged, holding D8: no change is made to the in-process reed path a verb takes with `LYM_TENTED` unset.
- Review: a verb with no broker request refuses inside a tent, naming the host shell (D6).
- Review: the creel and reed rows of `docs/overview.md` state that a tented verb reaches reed only through creel's daemon (D6), and that a tent that can reach the user's tmux sockets or reed's socket is refused (D7).

## PATTERN changes

- `PATTERN-strand-broker` — adds: Reaching reed's tmux server from a tent: via creel daemon's strand broker, for the caller its pane's identity record names; start, list, end or relaunch in scope; no caller text, keys or command line; a tent reaching a tmux socket or writing its guard directories is refused. (test)
