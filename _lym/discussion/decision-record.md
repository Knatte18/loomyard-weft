# Decision record: Let a tented agent drive its sandbox hubs through lym verbs

## Goal

A run session whose hub lists other hubs of the machine in `creel.sandbox_hubs` drives those sandbox hubs through one lym verb,
`lym sandbox <shortname> <verb> …`, whether or not it runs in a tent.
Inside a tent the verb goes through creel's strand broker, which runs the admitted lym verb on the host against the sandbox;
the tent gets no filesystem grant on any sandbox.
The verbs admitted, and the config keys refused, are one closed table in the package of `internal/sandboxhub/sandboxhub.go`.
This holds for every hub with sandboxes, not loomyard alone.

## Scope

In:

- The new verb `lym sandbox`, in its own CLI package `internal/sandboxcli/` (new), wired under the one root in `cmd/lym/main.go`.
- A sixth broker request, `sandbox`, in `internal/strandbroker/` and creel's daemon.
- The closed table of admitted sandbox verbs and its admission rules, in `internal/sandboxhub/`.
- The host runner that runs an admitted verb as a lym child in the sandbox's prime or in one of its task worktrees.
- A read of a sandbox run's records and logs through the same verb.
- The `PATTERN-strand-broker` change and its background, the shipped agent policy's list of host exits, and `docs/overview.md`'s sandbox text.

Out: every write D3's bound excludes, and the untented `env -C <sandbox prime> lym …` route, which keeps working as today.

## Decisions

### D1 — One verb, `lym sandbox`, on both sides of the tent

`lym sandbox <shortname> <verb path> [<slug>] [<payload>] [flags]` names a sandbox hub by its shortname and one row of D3's table.
Outside a tent it judges the request with the same admission as the host and runs the same runner itself.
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

Bound: the caller text is the payload, the flag values and the `records` path.
The host passes the payload and flag values to the lym child's argv after the row's fixed verb path, never through a shell, a pane or a config key;
the verb that receives them parses and validates them as it does for any caller.
The `records` path is opened only under D6's roots.

### D3 — The closed table of admitted verbs

Each row names a lym verb path, where it runs, whether it writes, the positional it takes and the flags it admits.
A flag the row does not declare, and any flag that names a file or reads standard input, are refused before anything runs.
A row that takes a slug refuses a slug with no worktree on this machine before anything runs, naming `board list` as the way forward.

Reads, admitted whatever the sandbox's tenting:

- In the prime: `board get`, `board list`, `board find`, `board labels`, `board profiles`;
  `config <module>` with `--print` or `--resolved`, and `--layer`;
  `tender status`; `beam status`.
- In the task worktree the slug names: `loom status`, `drift status`.
- `records`, per D6.

Writes, admitted only under D5:

- In the prime: `board upsert` and `board upsert-batch` with the payload alone, `board promote` with `--recipe`,
  `board set-status`, `board set-deps`, `board queue`, `board remove`;
  `config <module>` with `--set`, `--unset`, `--layer default` and `--why`, judged per D4;
  `tender pause` with `--grace`, `--hold` and `--why`, `tender resume` with `--why`, `tender revive`, each with an optional slug;
  `drift defer` with a slug.
- In the task worktree the slug names: `loom resume` with `--no-wait` and `--why`.

A config row with none of `--print`, `--resolved`, `--set` and `--unset` is refused, so no editor opens.
A run starts as any board task starts: `board upsert` or `board promote` files the task, `board set-status` with a null status releases it,
and the sandbox's dobby takes it.
`loom resume` relaunches the sandbox run's driver through the sandbox's own reed, under the sandbox's own tent policy.

Rationale: these are the verbs the entry lists for driving a sandbox.
The verbs' own guards still run in the child: a task session's `run_settings`, profile or account change is refused by `internal/boardcli/runsettings.go`,
and every default-layer config write passes the guard of `internal/configcli/hubwide.go`.

Bound: no row writes a sandbox's code, git, `_tenter/`, `creel` config, or Bolt files other than the board and config files those verbs write,
and no row starts or stops the sandbox's dobby or orch; `lym tenter approve` stays the operator's.
Text a write row puts on the sandbox's board reaches the sandbox prime's untented sessions, its orch and the agents its dobby starts there,
as data, the same way a tented strand's post reaches its own hub's orch; their own permissions, not the tent, bound what they do with it.

### D4 — Refused config writes

A `config` write row refuses, before the child runs:

- any write of the `creel` module, as `internal/configcli/hubwide.go` refuses today;
- any write of the `env` module, whose variables lym exports to every process it starts for the sandbox;
- a `--set` or `--unset` of a key, or of a dotted path under a key, that its module's `ConfigSpec` classifies `configengine.CategoryExecutable` or `configengine.CategorySourcedFile`;
- a `--set` of a `configengine.CategoryConfinement` key to a value that confines less than its current value, and any `--unset` of such a key.

Confinement values rank by how much they confine: on above any partial state, such as `tenting-shim-only`'s planned `shim`, above off.
The refusal names the key, its category and the operator or the sandbox's hub orch, writing from the sandbox's prime, as the way forward.

Rationale: an Executable or Sourced file key, and an exported variable, run what their value names in the sandbox's untented lym processes,
and lowering the sandbox's tenting would let the runs the tented caller files run unconfined.

Bound: the category is read from the module's spec on the host, with a path under a classified key taking that key's category,
so a key added later with one of these categories is refused with no change here.

### D5 — Writes only to a tented sandbox

Every write row is refused unless the sandbox's tenting state, as the shuttle engine resolves it for the sandbox's prime, is on:
the switch at its most confining value on a kernel that enforces tenter.
A switch that is off, partial, unreadable, or on in the state the engine reports as n/a refuses.
The one write admitted otherwise is a request whose only flags are one `--set` of `shuttle.tenting` to on, with `--layer default` and `--why`;
the refusal names that request as the way forward.
Reads pass whatever the state.

Rationale: a task filed on an untented sandbox runs its agents and their code unconfined on the host,
which would let a tented caller leave its tent through the sandbox.

Bound: the state is read on the host at each request, so a sandbox turned off since the last request refuses the next write.
Turning tenting on moves a sandbox's live sessions into tenter only as each restarts once idle, and one whose restart check is refused runs on as it was;
a write admitted in that window reaches such a session only through what the session reads, as in D3's bound.

### D6 — Reading a sandbox run's records and logs

The `records` row takes a slug and an optional path.
It has two roots: `_lym/` of that task's records worktree, and `.lym/` of its code worktree, which holds its logs and shuttle and shed state.
With no path it lists the files under both roots; with a path that opens with one root's name it prints that file.
The host reads it in process, with no child, through an `os.Root` opened at the root, so a `..` step or a link out of it fails.
It prints a regular file only, up to D7's output cap.

Rationale: a sandbox run's findings, gate output and halts are in these files, and no admitted lym verb prints them whole.

Bound: it reads only one sandbox task's two roots, never its code, Bolt, `_tenter/` or another hub's files.

### D7 — The host runner

The host runs a row as `selfexec.LymBinary` with the argv the row builds, in the sandbox's prime,
or in the task worktree `lymcwd.NamedWorktree` resolves for the slug.
Its environment is the daemon's own with every `LYM_` variable removed, and the strand-name variable set to the placed caller's name,
so the child's own sandbox guards see the caller and nothing names the caller's hub, worktree or code store.
It has no standard input and no terminal.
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

None open for the parent.

## Acceptance criteria

- A tier 0 test of the admission in `internal/sandboxhub/` drives one table of requests and pins, for D1, D3, D4 and D5:
  an admitted read on an untented sandbox; an admitted write on a tented one; an unknown row, an undeclared flag, a file flag, a slug with no worktree,
  and a config row with none of `--print`, `--resolved`, `--set` and `--unset` refused;
  an Executable key, a path under an Executable key, a Sourced file key, an `env` write and a `creel` write refused;
  `tenting=false` and an `--unset` of tenting refused;
  `tenting=true` alone admitted on an untented sandbox, while `tenting=true` with a second `--set`, and every other write there, are refused;
  a write refused on a sandbox whose switch is on in state n/a;
  a target its hub does not list, and its own hub, refused.
- `TestDecide` in `internal/strandbroker/decide_test.go` gains `sandbox` rows for D2: a placed task strand of a listing hub admitted, with the argv built from the row;
  a caller in the prime, an orchestrator and a peer in no pane refused.
- The tier 2 smoke test in `internal/creelcli/smoke_broker_test.go` gains a second hub listed in the first's `creel.sandbox_hubs`, for D1, D2, D6 and D7:
  a tented caller's `lym sandbox <shortname> board list` prints the sandbox's board, its `board upsert` lands on the sandbox's board,
  its `records` read prints a file of a sandbox task's records and refuses a `..` path,
  and a direct read of the sandbox's prime from the tent fails.
- Review: `lym sandbox --help` lists every row of the table and the refused config rules, rendered from the table (D1, D3).
- Review: `pattern/PATTERN-strand-broker.md` states the `sandbox` request, its caller text and its placement rule, and names the tests above as holding it (D2).
- Review: the header of `internal/tenting/agentpolicy/grants.yaml` that lists what a session can still reach names the `lym sandbox` route (D2).
- Review: `docs/overview.md`'s text on `creel.sandbox_hubs` names `lym sandbox` as how a tented run drives a sandbox (D1).

## PATTERN changes

- `PATTERN-strand-broker` — changes: A tent reaching reed's tmux server, code-store or records-store git writes, or a sandbox hub: via creel's broker, for the caller its pane's identity record names; no keys or command line, caller text only in typed fields; a tent's tmux socket or guard-directory write is refused.

## Notes for the plan writer

- The table belongs in `internal/sandboxhub/`, which both `internal/sandboxcli/` (new) and the broker's handler import; `internal/strandbroker/` stays free of CLI packages.
