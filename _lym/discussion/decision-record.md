## Goal

lym sandbox from a tent: the sandbox broker request, placement and docs

Takes: the Sketch's decision record whole, and sandbox-verb-host's judge, runner and typed request in internal/sandboxhub. Code facts the record does not state: the closed request set is the Verb* consts at internal/strandbroker/request.go:11; a new request touches creelengine/broker.go (VerbBroker* and IsBrokerVerb), strandbroker request.go, decide.go (Decide's switch), handler.go (brokerVerbOf, carryOut), handlereffects.go, client.go and doc.go; the caller is placed by Place (place.go:15) from readPeer's SO_PEERCRED and pidfd; the keep-warm cap is resolved in creelcli/brokerdial.go:34 and bounds each exchange in creelengine/brokercall.go; the creel server tracks no child today, so the daemon's wait on and end of live sandbox children at its stop is new; TestDecide at decide_test.go:106 is table-driven; the smoke test is TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker in creelcli/smoke_broker_test.go, tier 2, one hub today; drift defer's caller check is callerBy and checkParentCaller in internal/driftcli/amend.go:110-152, with tendercli.refuseCaller (cli.go:65) as the model. strandbroker importing sandboxhub must stay cycle free and import no CLI package.
Delivers: D2, the broker half: the sixth request `sandbox` carrying the typed fields alone, admitted only for a placed task strand whose own hub lists the target, judged by sandboxhub.Permits on the placed name, with a caller in the prime, an orchestrator, a program sender, a peer in no pane and the caller's own hub refused, and the request handled by sandbox-verb-host's judge and runner on the host. D1, the tented half: `lym sandbox` inside a tent sends the request to its own hub's creel daemon and prints what the host answers, exiting with the child's status. D7, the daemon half: the daemon waits on each sandbox child and ends its live children at its stop, and an exchange that passes the keep-warm cap after acceptance fails naming the row's read to check before a retry. D3's drift defer permit: callerBy and checkParentCaller check the reach first and ask sandboxhub.RunMayWrite only for a call the reach refuses, a failed permit read refusing with its cause, the deferral naming such a caller as the run's parent; driftcli/doc.go's Amend and defer section says so; drift amend unchanged. The PATTERN-strand-broker change in PATTERN.md and pattern/PATTERN-strand-broker.md, the grants.yaml header naming the `lym sandbox` route, and docs/overview.md's creel.sandbox_hubs text naming `lym sandbox`.
Exports: strandbroker's sandbox verb, request and answer types and the client method, whose production caller is internal/sandboxcli's tented path in this part; creelengine's broker verb constant, read by creelengine's IsBrokerVerb and strandbroker's handler in this part.

## Scope

The part changes these packages:

- internal/strandbroker (about 450 changed lines)
- internal/creelengine (about 140 changed lines)
- internal/creelcli (about 420 changed lines)
- internal/sandboxcli (about 100 changed lines)
- internal/driftcli (about 100 changed lines)
- pattern (about 25 changed lines)
- . (about 2 changed lines)
- internal/tenting/agentpolicy (about 5 changed lines)
- docs (about 10 changed lines)

## Decisions

### D1 — One verb, `lym sandbox`, on both sides of the tent

`lym sandbox <shortname> <verb path> [<slug>] [<payload>] [flags]` names a sandbox hub by its shortname and one row of D3's table.
Outside a tent it judges the request with the same table and key rules,
taking the caller from its environment's strand name as today's guards do, which is no boundary there, and runs the same runner itself.
Inside a tent it sends the request to its own hub's creel daemon as a `sandbox` broker request and prints what the host answers.
Either way it prints the child's standard output and standard error and exits with the child's exit status.
`lym sandbox --help` lists every row of the table and the refused config rules, rendered from the table.

Rationale: one spelling serves a run whether its hub tents or not, so stencils and task bodies name one command.
The shortname is the hub's own record, which `internal/hubregistry/` resolves, so the caller names no path.

Bound: the verb reaches only a hub its caller's hub lists, per D2, and only through a row of D3.

### D2 — The `sandbox` broker request and who may send it

The broker's closed request set gains a sixth request, `sandbox`.
It carries the target shortname, the table row's id, the slug for a row that runs in a task worktree or names a run,
the row's one positional payload when the row takes one, the values of the flags the row declares,
and for the `records` row of D6 a path relative to its root.
It carries no argv, environment, directory or key.
The daemon places the caller by its kernel credentials and its pane's identity record, as for every request,
and admits it only for a task strand whose own hub lists the target in `creel.sandbox_hubs`, judged by `sandboxhub.Permits` on the placed name.
A caller in the prime, an orchestrator, a program sender, a peer in no pane and a target equal to the caller's own hub are refused.
A tent can reach every hub's creel socket, so a request sent to another hub's daemon is refused there by placement,
since that daemon's reed holds no pane of the caller.
The target hub must be recorded on this machine with the path its Bolt shortname names, as `sandboxhub.RunMayWrite` requires today.

Rationale: the placed identity, not a name the tent sends, decides the permit, which turns today's guard against a mistaken write into a boundary.

Bound: the caller text is the slug, the payload, the flag values and the `records` path.
The host builds the lym child's argv as the row's fixed verb path and declared flags, then `--`, then the positionals the row's verb takes,
so no caller positional is parsed as a flag.
Those positionals are the payload, which for a `config` row is the module,
or the slug for `tender pause`, `tender resume`, `tender revive` and `drift defer`.
For `loom status`, `drift status` and `loom resume` the slug only selects the worktree the child runs in and never enters the argv.
The host never passes caller text through a shell, a pane or a config key.
The verb that receives them parses and validates them as it does for any caller.
The `records` path is opened only under D6's roots.

### D3 — The closed table of admitted verbs

Each row names a lym verb path, where it runs, whether it writes, the positional it takes and the flags it admits.
A flag the row does not declare, and any flag that names a file or reads standard input, are refused before anything runs.
A row that takes a slug admits it only when it equals the name of a task worktree that the sandbox hub's fabric lists on this machine,
compared as a plain name with no path separator and no `..`, judged on the host before `lymcwd.NamedWorktree` builds its location;
any other slug is refused before anything runs, saying that only a started task's slug is admitted
and naming `lym sandbox <shortname> board list` as the way forward.

Reads, admitted whatever the sandbox's tenting:

- In the prime: `board get`, `board list`, `board find`, `board labels`, `board profiles`;
  `config <module>` with `--print` or `--resolved`, and `--layer`;
  `tender status`; `beam status`.
- In the task worktree the slug names: `loom status`, `drift status`.
- `records`, per D6.

Writes, admitted only under D5:

- In the prime: `board upsert` and `board upsert-batch` with the payload alone, `board promote` with `--recipe`,
  `board set-status`, `board set-deps`, `board remove`;
  `config <module>` with `--set`, `--unset`, `--layer default` and `--why`, judged per D4;
  `tender pause` with `--grace`, `--hold` and `--why`, `tender resume` with `--why`, `tender revive`, each with an optional slug;
  `drift defer` with a slug.
- In the task worktree the slug names: `loom resume` with `--no-wait` and `--why`.

A config row with none of `--print`, `--resolved`, `--set` and `--unset` is refused, so no editor opens.
A run starts as any board task starts: `board upsert` or `board promote` files the task, `board set-status` with a null status releases it,
and the sandbox's dobby takes it.
`loom resume` wakes a parked driver or starts a detached `lym loom drive` in the sandbox's task worktree,
whose sessions start under the sandbox's own tent policy, read from the sandbox's Bolt checkout and config layers.
`drift defer`'s caller check also admits a caller that `sandboxhub.RunMayWrite` permits for the hub of the run's worktree, as `tendercli.refuseCaller` does:
it checks the reach first and asks the sandbox permit only for a call the reach refuses, and a failed permit read refuses naming its cause.
The deferral record names such a caller as the run's parent, as `callerBy` records every named caller.
That changes `callerBy` and `checkParentCaller` in `internal/driftcli/amend.go` and the Amend and defer section of `internal/driftcli/doc.go`;
`drift amend`'s check stays as it is.

Rationale: these are the verbs the entry lists for driving a sandbox.
The verbs' own guards still run in the child: a task session's `run_settings`, profile or account change is refused by `internal/boardcli/runsettings.go`,
and every default-layer config write passes the guard of `internal/configcli/hubwide.go`.

Bound: no row writes a sandbox's code, git, `_tenter/`, `creel` config, or Bolt files other than the board and config files those verbs write,
and no row starts or stops the sandbox's dobby or orch; `lym tenter approve` stays the operator's.
No row orders the sandbox's release queue, which stays with the sandbox's orch or the operator,
since `Board.MoveInQueue` in `internal/boardengine/queue.go` refuses every other session.
Text a write row puts on the sandbox's board reaches the sandbox prime's untented sessions, its orch and the agents its dobby starts there,
as data, the same way a tented strand's post reaches its own hub's orch; their own permissions, not the tent, bound what they do with it.

### D7 — The host runner

The host runs a row as `selfexec.LymBinary` with the argv the row builds, in the sandbox's prime,
or in the task worktree `lymcwd.NamedWorktree` resolves for the slug.
Its environment is a fixed list, taken from the environment of the process that runs the row, and nothing else of that environment:

- the names that `env.keep` in `internal/tenting/agentpolicy/grants.yaml` lists, its `LYM_*` left out;
- the names that locate the user's session and hold no secret:
  `SSH_AUTH_SOCK`, `XDG_RUNTIME_DIR`, `DBUS_SESSION_BUS_ADDRESS`, `TMUX_TMPDIR`, `DISPLAY` and `WAYLAND_DISPLAY`;
- the strand-name variable, set to the placed caller's name, so the child's own sandbox guards see the caller.

So no token in the daemon's environment, such as `GITHUB_TOKEN`, and none of the caller hub's `env` exports reaches the child,
which finds the GitHub login in lym's token cache or through `gh` instead.
The list is closed because a sandbox task's agent may write an `${env:NAME}` marker into its own worktree's config,
which no rule of D4 judges:
`drift status` loads that layer, and its refusal of a bad `drift.diff` prints the expanded value into the caller's tent.
The detached driver `loom resume` starts gets no `LYM_STRAND_NAME` when that name's hub shortname is not the hub of the run's worktree:
`spawnDetachedDrive` in `internal/loomcli/drivewiring.go` then sets its command's environment to its own minus that variable.
A resume by a session of the run's own hub keeps today's behaviour.
That driver outlives the child and the daemon's stop, by design.
The child has no standard input and no terminal.
It is logged through `internal/logger`, and the daemon waits on it; a daemon that stops ends its live sandbox children and waits on them.
The answer carries the exit status and the standard output and standard error, each cut at one named cap of 8 MiB, with a mark when cut.
An exchange that passes the keep-warm cap after the daemon accepted it fails naming the row's read, such as `board get` or `tender status`,
to check whether the write landed before a retry; the child runs on to its end.

Rationale: running the verb as a child reuses each verb's own code, guards and event record, with no second implementation in creel.

Bound: the child runs untented on the host with the caller's text only in its argv, under D3's flag table and D4's key rules.

## Constraints

- `PATTERN-strand-broker`: the request set is closed and carries no command line or argv; D2 widens it by one typed request, listed under PATTERN changes.
- Fact, from `internal/boardcli/runsettings.go` on this branch: a session whose strand name carries a slug and no orch role is refused a `run_settings`, profile or account change on every board,
  so a board write through D3 cannot set a config key through `run_settings`.
- Fact, from `internal/configcli/configcli.go` and `internal/configcli/hubwide.go` on this branch: every default-layer and machine-layer config write, of any module, passes `hubWriteRefusal`,
  which admits a task session only through the sandbox permit and refuses it the `creel` module.
- Fact, from `internal/shuttleengine/tenter.go` on this branch: in the tenting state n/a, on a kernel that cannot enforce tenter's file grants, sessions and code runs start unconfined whatever the switch says.
- Fact, from `internal/tenting/agentpolicy/grants.yaml` on this branch: the shipped agent policy grants no file path of another hub; it reaches every hub's creel socket.

## Auto-mode assumptions

- `lym beam start|stop` is left out; a sandbox's dobby is assumed up, started by the operator or the sandbox's orch.
- The output cap of 8 MiB is a pick that holds a large board list.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - overview-broker-verb-lists-miss-broker-sandbox (class consistency, severity MEDIUM, open in rounds 1)
  - sandbox-child-stop-reported-as-rerun (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- `TestDecide` in `internal/strandbroker/decide_test.go` gains `sandbox` rows for D2: a placed task strand of a listing hub admitted, with the argv built from the row;
  a caller in the prime, an orchestrator and a peer in no pane refused.
- The tier 2 smoke test in `internal/creelcli/smoke_broker_test.go` gains a second hub listed in the first's `creel.sandbox_hubs`, for D1, D2, D3, D6 and D7:
  a tented caller's `lym sandbox <shortname> board list` prints the sandbox's board, its `board upsert` lands on the sandbox's board,
  its `drift defer` of a sandbox task whose run has Drift rows is not refused by `drift defer`'s caller check,
  its `records` read prints a file of a sandbox task's records and refuses a `..` path,
  a symbolic link in a sandbox task's `_lym/` pointing outside the root, a link in its `.lym/logs/` to `../reed.json`,
  and `_lym` itself replaced by a link to a directory outside the records worktree,
  and a direct read of the sandbox's prime from the tent fails.
- Review: `pattern/PATTERN-strand-broker.md` states the `sandbox` request, its caller text and its placement rule, and names the tests above as holding it (D2).
- Review: the header of `internal/tenting/agentpolicy/grants.yaml` that lists what a session can still reach names the `lym sandbox` route (D2).
- Review: `docs/overview.md`'s text on `creel.sandbox_hubs` names `lym sandbox` as how a tented run drives a sandbox (D1).

## PATTERN changes

- `PATTERN-strand-broker` — changes: A tent reaching reed's tmux server, code-store or records-store git writes, or a sandbox hub: via creel's broker, for the caller its pane's identity record names; no keys or command line, caller text only in typed fields; a tent's tmux socket or guard-directory write is refused.
