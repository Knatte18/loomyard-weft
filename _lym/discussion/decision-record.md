# Route the verbs that need reed's tmux server through a lym daemon outside the tent

## Goal

A tented session, and code lym runs in a tent, reaches no tmux socket of the user's.
Every lym verb a tented session runs that needs reed's tmux server asks creel's daemon instead,
which runs outside every tent, places the asking process by the kernel and by records no tent can write,
and serves a closed set of strand requests checked against the caller's run and role.
No request types caller text into a pane, sends a key or hands over a command line, so no request reaches a pane shell that runs outside every tent.

## Scope

In:

- A strand broker served by creel's daemon: its request set, its caller placement and its scope rules.
- A strand identity record, written by reed outside every tent's grants, that the broker places callers by.
- Routing every reed call a lym verb makes from inside a tent through the broker (D6),
  the entry's named verbs included: `lym shuttle await-forks`, `shuttle run`, `agent` and `open`, loom's agent steps, burler, webster,
  and `lym gate test` handing a red verdict to a fixer (`internal/gatecli/detachfixer.go`).
- Refusing, with the host shell as the way forward, a verb inside a tent whose reed work has no broker request.
- The dobby keeping creel's daemon up while tenting is on.
- Refusing a session launch, revival or code-run confinement whose tent can connect to a socket in the user's tmux socket directories.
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
A tented verb that finds no daemon answering retries the connect under its keep-warm cap, then fails naming the dobby and the host shell's creel start as the way forward;
a tent itself starts no hub daemon (`hubgeom.RefuseHubDaemonFromSession`).

Rationale: creel's daemon already runs outside every tent, one per hub, and already drives shuttle from there;
a tented session must already reach its socket to post mail, so the broker needs no grant beyond the one creel's mail needs.

### D2 — The caller is placed by the kernel and by reed's strand identity record

Reed writes a strand identity record whenever it places a strand's pane, at a strand's add and at every replay, and removes it with the strand:
the strand's full name, its pane, its worktree and the strand that started it.
The record lives in a named `internal/lymdirs` directory under the per-user lym state directory, beside reed's launch scripts, outside every tent's grants.
Reed's existing `Parent` field and `LYM_PARENT` keep their meaning, the run's parent.
A broker request's caller is the strand whose pane process tree holds the connection's peer,
found from the peer credentials and pidfd as creel's peer resolution does (`internal/creelengine/peer_linux.go`),
with the pane's pids read from reed's tmux server by the daemon itself.
The broker reads the caller's name, run slug, role and worktree only from that pane's identity record, parsed through `internal/agentname`.
`reed.json`, `LYM_STRAND_NAME`, `LYM_PARENT` and every value the caller sends are never read for placement.
A peer in no pane, a pane with no identity record, a program sender, and any caller off Linux are refused every broker request.

Bound: a strand started before this change has no identity record and cannot use the broker until it is started or replayed again.

Rationale: a tent can rewrite its worktree's `.lym`, reed's state included, but not its kernel credentials, its place in a pane's process tree, or the per-user state directory, whose write the launch check refuses (`tenter-placeholders-state-probe`).

### D3 — The request set is closed: start, list, end and relaunch

- `start`: start one shuttle run from a typed spec (D5).
- `list`: the strands in the caller's scope (D4), each with its full name, guid, starter, run directory and liveness.
- `end`: end one strand, or every strand of one run, in the caller's scope, through shuttle's stop and `internal/runproc`, removing the strands and the run's tmux session as teardown does.
- `relaunch`: start one strand in the caller's scope again, in one of a closed set of kinds whose lines lym composes:
  `replay`, the stored line through `shuttleengine.RevivalWrap`, as tender's resume and revive do;
  `account`, the account move, to an account the hub maps;
  `loom-resume`, loom's resume of a parked driver, from the run's own record.

No request pastes or types caller text, sends a key, captures a pane, sets a tmux option or carries a command line, an argv or an environment.
The only text a brokered run types is what shuttle and loom compose themselves, through shuttle's guarded sends (`PATTERN-reed-panes`), in a host runner (D5).
The broker refuses `start` and `relaunch` while the hub's `shuttle.tenting` is off, since a tented caller then lives only until the switch restart reaches it.

Bound: a tented caller can start LLM provider sessions with a prompt it sends, end or relaunch strands, and read strand state, only within D4's scope.
It cannot type into, read the screen of, or run a command in any pane.
`replay` replays a stored line the session could edit, but `shuttleengine.RevivalWrap` strips any tenter wrap it holds and wraps the whole line again from the switch, which is on, and the hub's policy,
so every step of a replayed line runs inside tenter.
Nothing caps how many strands a caller starts beyond shuttle's account-room wait, as today.

### D4 — A request acts only within the caller's scope

- A task strand lists the strands of its own slug;
  starts strands only in its own pair's worktree, recorded as their starter;
  and ends or relaunches only strands it started, by the identity record's starter.
- An orch strand lists, ends and relaunches the strands of its own worktree and of every run that worktree parents, as fabric's origin record names the run's parent worktree;
  it starts strands in its own worktree and, for a loom driver start, in the worktree of a run it parents.
- No caller starts a strand in the orch role, so no brokered start mints a strand with an orch's scope or an orch's mail authority.
- Every other caller, and any request naming a strand, worktree or run outside that scope, is refused with an error naming the scope rule.

Rationale: the entry asks that each request is checked against the asking session's run and role;
a task strand's run is its slug, and the orch is the one role that acts on other runs' strands.

### D5 — A started or relaunched run is held by a detached host runner the daemon spawns

The `start` request is a typed spec of named fields: role, model choice, prompt text, output files, prompt engine, and the run flags of `shuttleengine.Spec`;
never a launch line, argv, shell, environment or working directory of the caller's choice.
The prompt travels as text in the request, read by the client inside its tent, so the broker opens no file a caller names.
The broker refuses a spec whose role fails the role grammar or is the orch role (D4), whose output files lie outside the target worktree's pair, or whose session is no LLM provider session.
The broker then sets the target worktree and the starter from D4 and D2 itself, and spawns, outside every tent, a detached `lym` runner whose argv it builds from those values alone,
logged through `internal/logger`, its path resolved through `selfexec.LymBinary`, reaped with `proc.Reap`,
and registered with `runproc.ChildRecord` under the target run's slug, under the beam's slug for a beam orch's own worktree, or under `runproc.HubOwner` for the prime's.
That runner drives the whole run: the launch, which shuttle composes and wraps in tenter with the check of D7, the prompt, the guarded sends of the run loop and the stop.
A `relaunch` runs in such a runner too.
The broker answers at once with the run's id and directory;
the tented verb waits on the run's files and on `list` under its keep-warm cap, and once the cap passes it exits naming the run, which a later call joins by its id.

Bound: the runner reads no file the request names; it only tests whether an output file exists, as shuttle's done check does.

Rationale: a run outlives a creel daemon restart on a binary replace only if the daemon does not hold it;
the run loop's sends then happen in a host process lym composed, never in the tent.

### D6 — A verb chooses its reed path once, by the tent mark

Each verb that reaches reed takes its reed access through one seam.
Inside a tent (`tenting.Inside`), the seam is the broker client of D3, and the verb never resolves a tmux socket (`internal/reedengine/socketfile.go`).
Creel's own client verbs make no reed read inside a tent: creel's daemon resolves a post's recipient and liveness itself.
A verb whose reed work no broker request covers, such as attaching, arranging windows or following clients, refuses inside a tent and names the host shell as the way forward.
Outside a tent, the seam is today's in-process reed engine, unchanged.

Bound: the tent mark is an environment variable a tented process can clear;
a process that clears it reaches for a socket directly and fails on the grant D7 refuses, so the mark chooses a path and never grants one.

### D7 — A tent that can connect to the user's tmux sockets is refused

Before every tented launch and revival and every code-run confinement (`shuttleengine.CodeRunConfinement`), the tenter check start in `internal/shuttleengine/tenter.go`
creates a listening canary socket, from outside the tent, in each of the user's tmux socket directories:
`tmux-<uid>` under `$TMUX_TMPDIR` as lym's process sees it, and `/tmp/tmux-<uid>`, creating a missing directory with mode 0700 as tmux does.
The probe inside the tent tries a connect to each canary without needing a `tmux` binary.
A tent that connects to any canary is refused like a tent that can write a guarded path, naming the directory and the hub's `_tenter/` grant as the way forward;
a code-run confinement refused this way runs no code, as today's refusals do.

Bound: a directory-level grant is caught whatever sockets the directory holds, every hub's and the user's default server's included;
a grant on one socket file that does not exist at the check is skipped by tenter's start and grants nothing.
A session started before this lands keeps its tent's reach until it is launched or replayed again.

Rationale: lym writes no policy, so only a check holds the goal on every hub; the kernel facts below make a granted socket the only way in.

### D8 — Without tenting, nothing changes

With `shuttle.tenting` off, or outside a tent, no verb asks the broker, no check of D7 runs, and every verb reaches reed in-process as today.

### D9 — File creel's mail placement gap as a note

The run files one note in the `closed-area` project:
creel places a mail sender through the strand name in `reed.json`, which a tented session can rewrite to post as another strand, an orch's included;
the note proposes placing mail senders through D2's identity record.

Rationale: the gap is the same one D2 closes for the broker, but mail placement is outside this entry, and only the operator makes a task of it.

## Constraints

- Landlock ABI 9 controls a pathname unix socket connect: tenter's ruleset handles `LANDLOCK_ACCESS_FS_RESOLVE_UNIX` and tenter needs ABI 9 for its landlock layer (tenter repository, internal/landlock/ruleset.go and internal/landlock/kernel.go, `minimumLandlockABI = 9`).
  lym's trial measured it on Linux 7.3, ABI 11, with tmux 3.6: a sibling domain with no grant on the socket fails `error connecting to <socket> (Permission denied)`, and one granted the socket's directory reaches the server (`docs/research/platform/landlock-trials-2026-12.md`, section 3).
- tenter goes on without a layer the machine lacks unless the grants file says `required: true` (tenter repository, cli/doc.go), so on a machine without Landlock ABI 9 a tent can connect to the canary; D7 then refuses.
- tenter's read-only mounts do not stop a connect: the kernel refuses a write with `EROFS` only on a regular file, directory or symlink (Linux fs/namei.c, `inode_permission`), so the socket grant is the one barrier.
- tenter starts each program in its own PID namespace (tenter repository, cli/doc.go).
  The kernel reports `SO_PEERCRED`'s pid in the reading process's PID namespace (Linux net/core/sock.c, `cred_to_ucred` through `pid_vnr`), so creel's daemon, in the host's namespace, reads a tented peer's host pid and finds its pane.
- `PATTERN-lym-files`: D2's identity record is per-worktree state kept under the per-user lym state directory, the same departure `reed-replay-rewr-followup-f23a98` took for launch scripts, which `pattern-lym-files-confined-state` amends the entry to admit; until then the change carries the same Pattern-Departure trailer.
- `PATTERN-daemon-wakeups`: a tented verb's wait on a brokered run and its connect retry take their cap from the keep-warm resolver.

## Auto-mode assumptions

D1, D4, D5 and D7's canary are auto-picks; the support log's question ledger holds each.

## Open risks

- A hub whose `_tenter/` grants a tmux socket directory, such as a policy granting `/tmp` while `TMUX_TMPDIR` is unset, has every tented launch, every replay at the next reed start and every confined gate run refused once D7 lands, until the operator narrows the policy from a host shell; `tenter-placeholders-state-probe` gives each session its own `TMPDIR`, which lets a policy drop `/tmp`.
- D1 needs no grant beyond creel's mail socket, but whether a hub's policy grants that socket is the hub's; `tenter-placeholders-state-probe` adds the `lym_temp` and `creel_dir` placeholders that let a policy name it.

## Acceptance criteria

- A broad test of `internal/strandbroker` (new), at the lowest tier with no tmux, holds the rules of D3, D4 and D5 over a table of callers and requests:
  a task strand starts, lists, ends and relaunches within its slug and the strands it started, and is refused another slug's strand, a strand it did not start and a worktree outside its pair;
  an orch acts on the strands of a run it parents and is refused one it does not;
  a start in the orch role, a caller with no identity record, a program sender, a start spec with an output file outside the target pair or no provider session, and a `start` or `relaunch` with the switch off are refused.
- A tmux-tier test over a hermetic reed server and creel daemon (`tmuxkit.Main`) holds D1, D2, D5 and D6 end to end.
  The daemon and the runner it spawns see the hermetic server's `TMUX_TMPDIR`;
  the caller, a process in a task strand's pane tree with `LYM_TENTED` set, sees `TMUX_TMPDIR` pointing at an empty directory.
  The caller starts a run through the broker with its prompt as text;
  the strand appears with the caller as its starter and its run's parent unchanged, its runner is a host process registered under the run's slug, and the caller's own `list` sees it.
  A process in another slug's pane tree whose `reed.json` record and `LYM_STRAND_NAME` both name the first strand neither lists nor ends it.
- A test of the dobby tick, at the lowest tier that holds the dobby's tests, holds D1's restart: with tenting on and no creel daemon answering, a tick starts one.
- A test in the tier the existing tenter check-start tests run in holds D7: a policy granting `tmux-<uid>` under a test `TMUX_TMPDIR` is refused naming that directory, for a launch and for a code-run confinement alike, and the same policy without that grant starts.
- An existing test outside a tent still passes unchanged, holding D8: no change is made to the in-process reed path a verb takes with `LYM_TENTED` unset.
- Review: the package docs of `internal/creelengine`, `internal/creelcli` and `internal/strandbroker` (new) state the broker verbs, the caller placement and the scope rules of D1 to D4, and `internal/lymdirs` names D2's identity directory.
- Review: the creel and reed rows of `docs/overview.md` state that a tented verb reaches reed only through creel's daemon (D6), and that a tent that can connect to the user's tmux sockets is refused (D7).
- Review: the board holds a note in the `closed-area` project naming creel's mail placement through `reed.json` (D9).

## PATTERN changes

- `PATTERN-strand-broker` — adds: Reaching reed's tmux server from a tent: only via creel daemon's strand broker, for the caller its pane's identity record names, by start, list, end or relaunch in scope; never caller text, keys or a command line; a tent reaching a tmux socket is refused. (test)

## Notes for the plan writer

- `lym shuttle await-forks` reads its own transcript; its one reed call resolves the caller's strand guid, which `list` answers.
- Creel's protocol verbs and their dispatch are in `internal/creelengine/protocol.go`; the shuttle side's reed surface is `shuttleengine.ReedOps`.
