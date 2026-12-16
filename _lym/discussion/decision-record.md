# lym's network module, and joining a peer by starting it

## Goal

Give lym's machine-to-machine code a Go module of its own, the network module, and make the farm its first consumer.
The network module holds peers and their approval, keys, links and pairing, the SSH entry,
the direct and ssh transports, the listener and the release channel over peer links.
The farm server and its sandbox sit in the same Go module as a consumer subtree.
The module imports nothing of lym; the compiler holds that boundary, and a fast test suite of its own runs with no hub, run, board or tmux.

Then make joining a farm peer one start step and one approval:
a started machine finds the machines it may serve on its tailnet and offers itself,
keeps its own setup current, comes back after a reboot and serves the slots the operator approved.
Trust stays explicit: only the operator's approval, confirmed by a pairing code shown on both machines, links two machines, per hub.

## Scope

In:

- The network module and its farm consumer subtree: a Go module in this repository, the packages that move into it,
  the job interface lym implements, the module's own test harness and a real sshd in a namespace container.
- The gate running the module's tests, and every repository-wide scan covering its tree.
- `lym peer start`, discovery on the tailnet, approval by pairing code, sshd's `AuthorizedKeysCommand`,
  root steps run once per machine, restart after a reboot, slots from the approval alone,
  the release channel to the operator's own `lym` on a linked machine, and `lym peer join` for the orchs.
- `docs/gate-farm.md`, `docs/overview.md`, the glossary and the PATTERN entries the change touches.

Out:

- A rendezvous server; see D17.
- A farm user's server that follows the operator's verified release: the board task `peer-watch-relea-followup-e1f1b8` owns it.
- Moving creel's machine mail onto peer links: a later consumer of the network module, which D2's named channels admit.
- A repository of its own for the module.

## Decisions

### D1 — The network module's place and path

The network module is a Go module in this repository at `lymnet/` (new), with its own `go.mod` and `go.sum`.
Its module path is `github.com/Knatte18/lymnet`, which does not lie under lym's module path.
lym's `go.mod` requires it at `v0.0.0` with a `replace` to `./lymnet`; the repository commits no `go.work`.
The module's `go` line equals lym's.

Rationale: Go's internal-package rule compares import paths, not directories or module boundaries:
`disallowInternal` in go1.26.8's `src/cmd/go/internal/load/pkg.go` allows an import when the importer's path has the internal package's parent as prefix.
An experiment with two modules showed a nested module at `example.com/a/farm` building with an import of `example.com/a/internal/x`,
and one at `example.com/afarm` refused with "use of internal package … not allowed", with or without a `go.work`.
So only a path outside lym's own makes the compiler hold the boundary.
`tools/deploy` and `internal/testkit/lymbin` build `./cmd/lym` from the repository root, where a `replace` resolves.
`go install …@version` refuses a module with `replace` directives, and nothing in lym builds or installs it that way.

### D2 — What the network module holds

The module holds two layers, and the network layer never imports the farm layer:

- The network layer: the peer record, offers, approval, keys and policy (today's `internal/peerengine`),
  the protocol and framing (`internal/farmwire`), the transport and link half of the listener (`internal/farmlisten`),
  the SSH entry's command words, the peer service and discovery (D12), pairing codes (D13) and the signed release channel (`internal/lymrelease`).
- The farm layer, its first consumer: the farm server, its scheduler and slot pool, the runner and its sandbox (`internal/farmserve`),
  the farm decisions of `internal/farmcore`, and the farm half of the listener: toolchain, dependency and lock-file provisioning.

A link carries consumer channels by name, so a later consumer adds a channel and no change to the network layer's code.
The CLI packages stay in lym: `internal/peercli`, `internal/gatecli`, `internal/machinecli`, the views, and `cmd/lym`'s farm modes,
which become thin wiring that calls the module's entry points with lym's implementations.
`internal/gateslot` stays in lym for the hub side and imports the module's types; the farm server's own slot pool moves into the farm layer.
`farmwire`'s route test admits the peer service as a speaker of `farmwire` that carries no tier run.
The package split inside the module is Plan's.

Rationale: the parent's decision of 2026-12-16 makes part 1 lym's network module, with the farm as one consumer.
Today `internal/farmserve` and `internal/farmlisten` import `gaterun`, `gateslot` and `configengine`,
while `gateslot` and `gatecli` import `farmwire` and `farmcore`.
Only the one direction, lym importing the module, breaks that cycle.

### D3 — The module's seams into lym

The module defines two interfaces, and lym implements both:

- The job interface: a job goes in as a tree, its commands and its toolchain, and a result comes out.
  `cmd/lym` builds it on `gaterun.Attempt` and its runner.
- The hub facts reader: the peer service asks it, at each offer exchange and each approval, for this machine's hubs with `gate.farm.enabled` on,
  each with its origin, its `gate.farm.peers` and its `gate.farm.packages`.
  `cmd/lym` builds it on `hubregistry` and `configengine`.

Every other fact the module needs from lym arrives as plain data at start:
base directories, settings values, language rows' farm facts by kind, the machine name, the `lym` binary's path and the boot id file's path.
The module's farm layer declares the toolchain and dependency kind names its registries hold, and exports their lists;
a `tier0` test in the module holds every kind registry to those lists.
`cmd/lym` hands each farm language row's facts under those names, built from `langtable.Shipped()`.
The module imports nothing under `github.com/Knatte18/loomyard`, and its `go.mod` requires no lym module.

The module's tests take three inputs from lym through stand-ins, each held by a contract test in lym:

- The job interface, through a stand-in in the module's starter package that runs a job's commands directly (D4);
  a contract test runs the same jobs through the stand-in and through lym's job implementation and compares their result frames.
- The hub facts reader, through a stand-in in the module's plain test-support package that returns one of its named fact sets, and no other;
  a contract test builds, for each named fact set, `hubforge` hubs with their farm settings set through `configengine`,
  and finds that lym's reader returns that fact set.
- Language facts, through named language fact sets in the plain test-support package, one of them the facts of every shipped farm language;
  a contract test finds each set equal to what `cmd/lym` builds from `langtable.Shipped()` for the languages the set names,
  and the shipped set naming exactly `langtable.Shipped().FarmLanguages()`.

A release is probed by running the release's own `lym` with `quarry probe` before it is installed, and no module test builds `lym` (D5),
so the tests that install or push a release, D16's among them, stay in lym and use `lymbin`;
the module keeps those of its release tests that run no probe.

Rationale: the entry asks for a small job interface the gate side implements and the compiler holding the boundary.
Hub facts change while the peer service runs, so they are read, not handed in once.
Handing settings and rows as data keeps `configengine` and `langtable` the sole readers of config and rows, as PATTERN-config-layers and PATTERN-language-table require.
The module cannot run `gaterun`, `hubregistry`, `configengine` or `langtable`, so its tests need the three stand-ins.
They are working stand-ins for lym's own implementations and rows, the exceptions the PATTERN-test-stand-ins change below names.
Today the farm tests read `langtable.Shipped()` (`internal/testkit/farmkit/farmkit.go` and the `farmlisten` and `farmserve` tests),
and `TestKindRegistries_CoverEveryDeclaredKind` in `internal/farmserve/language_test.go` holds the registries to lym's declared kinds.
A release stand-in would need a stand-in for the probe as well, while `lymbin` already builds the `lym` the probe runs.

### D4 — The module owns its own base concerns

Where a lym PATTERN entry names one lym package as the sole owner of a concern the module needs,
the module has one owner package of its own for that concern, and no other module package does it:
JSON records rewritten tolerantly, locks, temp directories, links, file watches, process starts and their logging, git on its tree store, the farm server's slot pool, and the path names under the base directories lym hands in.
The test concerns have counterparts too, which D5 describes:

- the module's tier check, for `tiergate.Require`;
- its test main, for `tmuxkit.Main` and the hermetic git setup;
- its plain test-support package, for the kits under `internal/testkit/<kit>/`, under the same `os/exec` ban;
- its starter package, for `lymbin`'s exemption from that ban: it alone starts the re-executed helper roles, `sshd`, `newuidmap`, `newgidmap`
  and the job stand-in's job commands (D3), and no other test-support package of the module imports it;
- its re-executed helper role, started through the starter package, for `lymbin.StartFarm` as the one starter of a farm server.

Each keeps the lym rule's contract, such as never refusing an unknown key in a record.
The module uses the standard library and third-party modules lym already requires, at the versions lym's `go.mod` requires.
PATTERN-network-module (new) states the rule once; PATTERN-test-isolation and PATTERN-test-speed name the counterparts,
and the other lym entries that name an owner stay as they are.

Rationale: the module cannot import `internal/state`, `internal/lock`, `internal/lymtemp`, `internal/fslink`, `internal/fswatch`, `internal/logger`, `internal/gitexec`, `internal/gateslot` or `internal/lymdirs`.
Moving those packages into the module would make lym's base a part of its network module.
One counterpart per concern keeps every rule's single owner inside each module.

### D5 — The module's own test harness

Every test package of the module calls the module's test main, which does what lym's `tmuxkit.Main` does short of tmux:
a private run directory for `TMPDIR` and the state directory variables, hermetic git, removal after the run, the leftover-process scan and the positional-argument refusal.
Its tier check reads the same tier variable `tiergate.Require` reads, and lym's tiergate tests pin that the two names are equal.
A test that needs a farm server, runner, keys or entry process re-executes its own test binary in a helper role, chosen by an environment variable,
through the module's entry points; no module test builds `lym`.
Shared module test support, today's `internal/testkit/farmkit` and the farm part of `internal/testkit/releasekit`, moves into the module's plain test-support package,
and `farmkit`'s listener options take the shipped language fact set (D3);
a test starts a helper role only through the module's starter package.
lym's tests may import both; no non-test lym file does.
Tests of `cmd/lym`'s wiring of the farm modes, and the release tests D3 keeps in lym, stay in lym with `lymbin`.

Rationale: a separate module cannot import `internal/testkit`.
`farmserve`'s binary-driven tests start `lym farm …` only to reach the server and runner entry points, which the module will export.
`internal/testkit/lymbin`'s helper roles and `internal/farmlisten`'s tent-peer helper are the precedent for a re-executed test binary.

### D6 — A real sshd in a namespace container

The module's starter package runs a real `sshd` in an unprivileged user, mount and network namespace with its own root.
The namespace maps the test user to root and the user's subordinate ids through `newuidmap` and `newgidmap`.
The container root is a tmpfs with the system directories bound in, a mode-755 `/run/sshd` and a bound `shadow` file that unlocks the login user.
The keys command and each forced command are root-owned wrapper scripts on the container's own paths,
which set the helper-role variable and execute the test binary, since sshd hands them none of the test's environment.
The SSH entry, the forced command, `permitlisten`, the reverse forward and D8's keys command are tested against it.
A test needing it is `tier1`. Where `sshd`, `newuidmap` or a subordinate id range is missing it skips,
with a reason the farm reruns on the hub's machine: a program not on PATH, or a skip inside a farm run.

Rationale: an experiment with OpenSSH 10.2p1 on this machine found four requirements.
With `--map-root-user` alone, sshd's pre-authentication child failed `setgroups`.
A world-writable `/run/sshd` was refused, the locked root account refused the login,
and `AuthorizedKeysCommand` was refused under `/tmp` and under the host's `/run`, whose owners the namespace does not map.
With its own root, the login succeeded and the keys command's forced command ran.
No container runtime is installed here, and the repository already uses namespaces.

### D7 — The gate runs the module's tests

`lym gate test` with no target runs the network module's packages in every tier, beside lym's.
`lym gate test ./lymnet/<pkg>` runs that package inside the module.
A farm run of lym's own tests provisions the dependencies of every module of the run from each module's `go.sum`.
Every repository-wide scan that holds a PATTERN rule over lym's files covers the module's tree too, applying D4's counterparts as owners:
the tier lint, the test-main scan and the testkit scans among them, and the file-length ratchet.
The testkit scans hold the module's plain test-support package to the `os/exec` ban and exempt its starter package alone, as they exempt `lymbin`,
and they fail on a test-support package of the module that imports the starter package.
The gate's choice of a tier's packages reads the module's tier check as it reads `tiergate.Require`.

Rationale: from the root, `./...` omits a nested module's packages with or without a `go.work`,
`internal/gatecli` documents that a wildcard holds no package of a nested module,
and `internal/impactset` falls back to the whole tier for a file of a nested module.
Without this the module's tests would never run in a gate.
`internal/farmlisten`'s Go provisioning reads one `go.sum`, while a run inside the module resolves from the module's own.

### D8 — sshd asks lym for the farm user's keys

On a farm-user machine, the root step writes sshd's drop-in with `AuthorizedKeysCommand` inside a `Match User` block for the farm user alone.
`AuthorizedKeysCommandUser` there is the farm user, so sshd never runs the farm user's `lym` as root.
The command is a root-owned wrapper on a root-owned path that the root step writes.
The wrapper exits with no output unless its login-user argument is the farm user, and only then runs the farm user's `lym` in a new farm mode that prints the key lines.
It prints a line only for each peer the policy approves:
`restrict`, the peer's `permitlisten` ports and the forced command `lym farm entry <peer>`, as the peer setup script writes them today.
Each policy peer gains its public key, so the policy is the one source the keys mode reads.
The policy is thereby the farm account's login allow-list, and only the operator's user may write it.
It lives in a directory the root step gives to the operator, readable by the farm user;
`lym peer approve`, `revoke`, `serve` and `keep-off` write it there directly.
A machine whose root step never ran has no policy directory: the change stays in the peer record,
and the verb names `lym peer start`, which writes the current root-step scripts and prints their commands.
The peer service and `lym peer start` write the policy from the record whenever the two differ,
so a change made before the root step reaches the policy once the directory exists.
A revoke or a narrowing approval parks the dropped ports: they stay out of a new approval
until no connection that authenticated with the revoked key can still hold them.
An approval that changes an approved peer's public key revokes the old key:
it parks all the peer's earlier ports, and the peer gets new ports for every hub it approves, the unchanged origins included.
sshd applies `permitlisten` when a forward is requested, and a client that opens no session, as `ssh -N -R` does, runs no forced command,
so such a connection keeps its listener while it lasts, whatever the policy says later.
The parked entry records the boot it was made in, read from `/proc/sys/kernel/random/boot_id`, and carries no setup revision,
since no revoke or approval raises one (D9).
Every run of the peer setup script records the boot it ran in beside the revision D9 names.
An entry is freed once that recorded revision is the drop-in's or later and the current boot differs from both the entry's boot and the root step's:
a boot ends every connection, and before the drop-in's root step the `authorized_keys` an older root step wrote still lets the revoked key log in.
An entry an earlier build wrote records no boot, and is freed by the same rule with only the root step's boot to differ from.
The old setup-applied file and the entries' setup revisions are no longer read.
When no port is left free, the refusal names the steps that free parked ports:
where the drop-in's root step has not run, `lym peer start` and the root step it prints, then a reboot;
elsewhere a reboot of the farm machine, or `wsl --shutdown` on the Windows host of a WSL farm.
The entry's `forward` word, which reads the policy once today, rechecks it each minute and ends when the peer's ports there changed,
so a revoked peer's forward session ends within a minute; its ports stay parked all the same.
The root step leaves the farm user's `authorized_keys` empty and root-owned.
Own-user mode keeps writing its link line into the operator's own `authorized_keys`, which needs no root.

Bound: the farm user's `lym` decides which keys may log in as the farm user and no other account,
since sshd asks the command for that user alone and the wrapper checks the user again.
A compromised farm user can make its `lym` print any key line, without `restrict` or the forced command included, for its own account alone.
That is accepted: it already holds that account's shell and network,
and it owns its home directory, so today it can put another `.ssh` in place of the root-owned one.
The farm user cannot write the policy.
A parked port waits for the farm machine's next boot after its revoke and after the drop-in's root step;
a later rerun of a root step records its own boot, which only parks a port longer.
A key that a new approval replaced holds no port the new approval uses, since its ports are parked as a revoke's are.

Rationale: the entry asks that a new peer need no root step.
sshd(8) describes `permitlisten` as limiting "remote port forwarding with the ssh(1) -R option";
that sshd keeps a forward it granted after the keys command stops printing the key follows from that per-request check and was not run here.
That `wsl --shutdown` gives the distribution a new boot id rests on WSL 2 restarting its VM's kernel, and was not run here either.
Today `Approve` in `internal/peerengine/record.go` overwrites a peer's public key, and `pinHubs` keeps each unchanged origin's port,
so without the key rule the old key's holder would keep listening on the port the farm dials.
sshd(8) runs `AuthorizedKeysCommand` as `AuthorizedKeysCommandUser` and requires the command's path to be root-owned and not group or world-writable,
which D6's experiment showed it enforces; sshd_config(5) lets a `Match User` block set both keys.

### D9 — Root steps run once per machine, and never run the farm user's binary

A machine's root steps are the Windows farm setup script and the peer setup script in the distribution.
The farm machine's own `lym` writes both, and the hub side stops writing the Windows script.
The Windows script carries no hub data, is named `lym-farm-setup.cmd` so an older script's task cleanup never matches it,
and is reached from Windows at the distribution's `\\wsl.localhost\<distro>\…` path; `lym peer start` also prints it.
Its last step runs `lym peer start` in the distribution as the operator's user, which takes up the farm user it made (D11).
The peer setup script installs the operator's `lym` as the farm user's server, checks as the farm user that its keys mode answers,
and only then writes D8's drop-in, so a farm user's `lym` without the keys mode never locks the peers out.
The keys mode fails that check when a policy peer has no public key, and the refusal names `lym peer start`, which writes the policy anew.
The peer setup script carries the sshd port, but neither the policy nor any key.
Each script records the revision it carries; a `lym` whose setup needs a later revision names `lym peer start`,
which writes the scripts anew at that revision and prints the command of each one to run.
The revision rises only when a root step itself changes, never for an approve, revoke, keep-off or serve.
It is recorded under a new file name, since the file today's script writes counts those changes too and may hold a higher number;
the peer setup script records beside it the boot it ran in, which D8's parked ports read.
A script reruns only for a new revision, for an approved package the machine lacks and for a changed SSH port.
A changed port reruns both, since sshd's drop-in and the Windows port proxy each hold it.
The OS packages a hub needs are shown in the approval (D13), which the operator accepts with the same yes.
The listener's `packages` word stays the way a hub learns that the farm machine lacks one; its line names the farm machine's root step.
A root step never executes a file the farm user can write.

Bound: a package a hub adds after approval waits for that hub's next approval and the next root step.

Rationale: the seen setup copied the Windows script from the hub machine, and a stale copy still wrote the old SSH setup.
Root in the farm's distribution reaches the Windows host's files, so the farm user's `lym` running as root would undo PATTERN-gate-farm's never-root clause.
Microsoft's WSL documentation, "Working across file systems", names `\\wsl.localhost\<distro>` as the Windows path to a distribution's files;
the `[automount]` and `[interop]` keys of wsl.conf govern Windows drives in Linux and Windows programs started from Linux, not that path.

### D10 — A farm comes back after a reboot

On Windows, the farm setup script registers one scheduled task, `lym farm logon`, at the operator's logon, run with highest privileges.
The task opens the minimized `lymfarm SSH` window that keeps the distribution running,
points the SSH port and the discovery port (D12) at WSL's current NAT address, and refreshes their firewall rules.
The SSH port keeps today's listen address, every address of the host.
The discovery port listens on the host's tailnet address alone, read from the host's `tailscale`, with its firewall rule scoped to that address;
after the SSH port is up, the task retries that read for up to ten minutes, and skips it on a host with no `tailscale`.
It runs nothing inside the distribution as root.
The farm setup script, which runs as administrator, registers the task and then runs the task's steps once itself.
The task is registered through PowerShell's `Register-ScheduledTask`, with the operator's logon as trigger and an interactive principal.
On a Linux machine with systemd, `lym peer start` writes and enables a user unit for the peer service and, in own-user mode, one for the farm server,
and enables lingering for the operator's user.
Once a unit exists, `lym peer start` and `lym machine start` start that process only through it.
The peer service's unit has `Restart=always`.
The own-user farm server's unit has `Restart=on-failure`, which covers a crash,
and `RestartPreventExitStatus=` naming the exit statuses of a failed start probe and of a server already running.
That server never drains for another: an own-user start reads no pairing and hands none over.
It takes a new `lym` as today, by replacing its own process with the installed one, so the unit's main process stays.
Where an own-user server started before the unit existed still serves, `lym peer start` enables the unit without starting it and says so;
the unit takes over at the next boot, or at the next `lym machine start` once that server has ended.
A farm user's server comes back as today: the first gate call that finds no farm connected starts it over SSH.

Bound: a Windows farm that reboots to the sign-in screen serves nothing until the operator signs in.
Whether the logon task sets the port proxy with no prompt is unobserved.
Where it cannot, whether the task fails to start or its netsh step is refused, a hub's farm call finds the farm unreachable that boot,
until the operator runs `lym-farm-setup.cmd` again as administrator, which runs the task's steps once itself.
A machine where lingering is refused names `loginctl enable-linger <user>` as a root step, once.
The units' processes run outside every lym session's memory caps, like lym's other machine-wide processes, and bound themselves as the farm server does.

Rationale: the seen setup needed the farm started by hand after a reboot; nothing in lym starts it today.
The setup script points the port at the address it read, so the proxy must be refreshed at each logon:
Microsoft's "Comparing WSL Versions" gives WSL 2 "a unique IP address that will change on restart".
Microsoft's `Principal.LogonType` page says an interactive-token task runs "only in an existing interactive session",
and that the password logon type needs its password at registration;
`schtasks /create` is not used, since its page says it always prompts for a password unless given one.
`New-ScheduledTaskPrincipal`'s page gives `-RunLevel Highest` as running with the highest privileges.
That such a task sets the port proxy with no prompt is inferred from those pages, not observed; the live trial checks it.
Today's setup script already runs `netsh interface portproxy` elevated, with a given `listenaddress`.
systemd.service(5) of systemd 259 on this machine lists `always` and `on-failure` among `Restart=`'s values,
and says `RestartPreventExitStatus=` takes exit statuses "that, when returned by the main service process, will prevent automatic service restarts,
regardless of the restart setting configured with Restart=".
Lingering for one's own user needs no root by default:
logind's polkit action `org.freedesktop.login1.set-self-linger` defaults to `yes` in systemd 259 on this machine.

### D11 — `lym peer start` is the one start step

`lym peer start` readies a machine to link and serve:
on its first run it records the serving mode, own-user when the machine has no farm user and farm-user otherwise;
it writes the restart of D10, starts the peer service and, in own-user mode, the farm server, which runs its start probes.
A WSL distribution with neither a farm user nor a recorded mode is the exception:
the run records no mode, starts nothing and prints the Windows script as the missing root step,
whose last step runs `lym peer start` again, now with the farm user in place.
An operator who wants no farm user there records own-user mode first with `lym peer serve on --own-user`.
Such a distribution, one that only sends included, keeps the token flow, since only the Windows script proxies the discovery port.
Each run records the SSH port this machine's offers name: the port `--ssh-port` gives, else the one the peer record names,
else 2222 in a WSL distribution with a farm user, or with neither a farm user nor a recorded mode, where the Windows port proxy carries it,
and 22 on any other machine, farm-user or not, since the drop-in's `Port` line replaces sshd's default of 22.
On a farm-user machine it then writes the peer setup script, which needs that port and no host.
It prints each root step the machine still lacks with its command, and nothing else to do.
Run again, it changes nothing that already holds, and it never changes a recorded serving mode or a `serve off`.
It runs under a strand, so an orch can take it, and refuses inside a tent.
`lym machine start` starts the peer service too once a `lym peer start` has started it, which the exception's run does not.

Bound: it grants nothing: no peer, hub or slot comes from it.
The discovery port it opens is reached as D12's bound states.
Under a strand, a first run may record the serving mode and the SSH port, write and enable the units, enable lingering,
and start the peer service and the own-user farm server, which serves no peer until the operator approves one.
A later run under a strand starts only what the record allows.

Rationale: the entry asks for one start step and lets the orchs start the farm.

### D12 — Discovery on the tailnet

The peer service is a long-lived process of the operator's user, a `lym farm` mode, started by `lym peer start`.
On a machine with `tailscale`, it reads its tailnet addresses and peers from `tailscale status --json`, again each minute and whenever the read failed,
listens on a named port on those addresses alone, and dials that port on each online peer of the same tailnet user.
It answers a connection only from an address that status lists for a peer of its own `UserID`.
In a WSL distribution, which cannot run the Windows host's `tailscale`, it listens on the distribution's address that D10's port proxy reaches and dials no one:
the other machine dials the host's tailnet address.
Two services that meet exchange offers, the public data a `lympeer1.` token holds,
with the hubs D3's reader returns and each hub's OS packages.
An offer also names the SSH destination the machine takes logins at: its login user, its tailnet address and D11's SSH port.
The login user is the farm user on a farm-user machine, and the operator's user on any other, which names none while no sshd answers on that port.
A WSL distribution cannot read its host's tailnet address, so its offer leaves the host out,
and the machine that dialled it fills in the address it dialled, taken from its own `tailscale` status.
`lym peer offer` with no `--ssh` puts the same destination in its token;
in a WSL distribution it says that the token names no host and that `--ssh` gives one.
Each side records the other's offer as pending, making a key for that peer when it has none.
A key discovery made carries a mark, which an approval of that peer or a `lym peer offer` for it removes.
Pending offers are keyed by machine name and public key, and a newer offer replaces the older one of the same two.
At most 64 are held, and at most 8 from one source address; an offer expires 7 days after it was last exchanged.
An address at its cap loses its own oldest offer, and a full store refuses an offer from another address, so no address evicts another's.
In a WSL distribution, where every source is one address, the 64 alone hold and the oldest offer goes.
An offer that expires or that a cap pushed out leaves its peer's key, since the other machine may have approved it already;
at most 256 marked keys are held, and past that the oldest with no pending offer goes.
A link stays open only between approved peers.

Bound: a pending offer grants nothing and never changes an approved peer's entry;
an offer under an approved peer's name with other keys waits as pending for a new approval.
Only machines of the operator's own tailnet user get an answer, and so learn a machine's hub origins.
A WSL farm cannot hold that check: the port proxy hands it every connection from the Windows host's address.
It answers any tailnet member the proxy lets in, and the host's own programs.
All of them share the one cap, so a flood there can push out a genuine offer until its next exchange,
and a longer one its key, after which an approval the other machine gave must be given again;
the token flow with `--ssh` is the way past it.
A tagged machine runs no discovery and keeps the token flow, and discovery neither dials nor answers a tagged peer,
since a tagged node's `UserID` names the user who created it, not the identity it runs as.
Two WSL distributions never find each other, since neither dials; they keep the token flow.
A machine without `tailscale` runs no discovery and keeps the token flow.

Rationale: a machine that only serves has no hub and no orch, so finding a peer cannot rest on the orchs.
The entry wants machines on one tailnet to find each other with no further step.
The documented farm joins its Windows host to the tailnet and runs its distribution under NAT with interop off, per `docs/gate-farm.md`.
`tailscale status --json` of tailscale 1.106.4 on this machine holds the fields discovery reads:
`Self.TailscaleIPs`, `Self.UserID`, `Peer[].TailscaleIPs`, `Peer[].Online` and `Peer[].UserID`.
Tailscale's source at v1.106.4 marks a tagged node by a non-empty `Tags` in `ipnstate.PeerStatus`, which `PeerStatus.IsTagged` tests;
discovery reads `Self.Tags` to skip itself and `Peer[].Tags` to skip a peer, and takes an absent or empty list as untagged.
There `tailcfg.Node.User` is "the user who created the node",
and its comment adds: "If ACL tags are in use for the node then it doesn't reflect the ACL identity that the node is running as."
So a same-`UserID` check alone would admit a tagged node the operator created.

### D13 — Approval by pairing code

`lym peer approve <machine>` with no `--offer` takes the pending offer for that machine.
While two pending offers name that machine, it refuses and names the way forward:
`--offer` with a fresh `lym peer offer` token from the other machine, made with `--ssh` where that machine is a WSL distribution.
It shows the pairing code, the hubs the approval opens by origin, the slot cap, each hub's OS packages
and, when this machine trusts no release key, the peer's release key, which the same yes pins.
It asks for one yes on the terminal and refuses with no terminal.
The pairing code is derived from both machines' offers, so both machines show the same code.
It is the first 130 bits of a SHA-256, shown as 26 base32 characters in groups,
over both machines' names and public keys, ordered by key, and the release key both trust once approved, if any.
The first yes may pin that release key, which leaves the code the second machine shows unchanged.
An offer may carry no release key, from a machine that trusts none; `lym peer offer` and discovery no longer refuse there.
`--offer <token>` keeps the manual path, and `--hubs` and `--slots` keep their meaning.
The refusals inside a tent and under a strand stay.
A hub added later asks for its own approval of that hub the same way.

Bound: a machine trusts no release key when it holds neither a pin nor a release key of its own;
only such a machine pins on the yes.
An offer whose release key differs from the key this machine trusts is refused as today.
A machine that trusts a key approves an offer with no release key; the offering machine pins on its own yes.
Where neither side trusts a key, the approval prints that no release travels between the two until both trust one key,
which `lym machine release trust` or a new approval after one side has made a key gives.
A machine between the two that offers each a key of its own must make both codes equal, about 2^65 hashes at this length.

Rationale: the entry asks for one pairing code confirmed by one yes on each machine,
and an approval that shows which hubs, and so which code, it opens.
The pin by the same yes replaces the seen hand pinning of the hub machine's release key.
`lymrelease` trusts a machine's own key when it has one and no pin, so "pins none" alone would let a hub machine replace its own trust root.

### D14 — Slots come from the approval alone

A peer's `--slots` cap is the one count of its runs on the farm.
The farm server's pool is the sum of the caps of the peers it serves.
It reads that sum from the policy at every lease and resizes its pool live, and its queue report carries the current pool.
`gate.farm.slots` is removed from every layer, machine layers included, through `hubreconcile`'s move table.
The handoff carries no count, and the start no longer drains and restarts a farm that offers fewer slots.
`lym peer approve` prints the sum of the machine's caps beside the server's default count for its threads.
`gate.farm.tier_parallel` and `lym gate farm throttle` stay.

Bound: a sum above the machine's threads is the operator's choice, named but never refused.

Rationale: the seen override of `gate.farm.slots` on the hub machine capped the farm below the approved slots.
The server sizes its pool once at start today, which would keep an old sum after an approval.

### D15 — `lym peer join` for the orchs

`lym peer join <machine>` is the orch's verb for the groundwork.
It reads the peer service's state for that machine and says what each side lacks, the root steps among it.
It starts the peer service here when it is down and a `lym peer start` has started it here before;
otherwise it names `lym peer start` as the lack.
It ends by naming the approval the operator gives on each machine.
The orch reaches the other machine's orch through creel's machine mail when that machine has one, to run `lym peer start` there.
It runs under a strand and refuses inside a tent.

Bound: it approves nothing and writes no policy.

Rationale: the entry has the orchs do the groundwork and never the approval.

### D16 — Releases reach the operator's own `lym` over the peer service

The peer service of a linked machine carries signed releases both ways, as farm links do:
it pushes a newer verified release it holds, and it installs one only when verified against the trusted key, newer and probed,
then restarts on it once idle.
The operator's own `lym` on a farm-user machine that holds no hub so takes the operator's deploys.

Rationale: the seen setup built `lym` on the farm machine by hand, and PATTERN-lym-release's rule holds on this channel.

### D17 — Machines off a tailnet

A machine that cannot join a tailnet keeps the paths lym has: `lym peer offer` and `lym peer approve --offer`,
the outbound SSH transport, `gate.farm.transport: ssh`, or one fixed farm through `gate.farm.ssh`.
The operator picks among them, as today.
No rendezvous server is built.

Rationale: two of the entry's three ways exist, and the third is more to run and more to attack.

### D18 — Docs and glossary

`docs/gate-farm.md` describes the start step, discovery, the approval by pairing code, the root steps and the restart.
`docs/overview.md` names the network module.
The glossary gains these lines:

- **network module**: the Go module in lym's repository, `lymnet`, that holds lym's machine-to-machine code, with the farm as one consumer. Never: farm module, net package.
- **pairing code**: the code both machines show for one approval, derived from both machines' offers, that the operator checks before the yes. Never: PIN, token.
- **peer service**: the operator's process on a machine that finds tailnet peers, exchanges offers, keeps the policy in step with the peer record and carries releases between linked machines. Never: daemon, agent.

`peer service` and `pairing code` also get a line in the core glossary.

Rationale: lym's words section asks for a glossary line for each term the design adds.

### Added after Discussion (arbiter, 2026-12-16): creel's machine mail stays on its Slack relay in this task (F14)

Decision: creel's machine mail does not move onto peer links in this task. The network module is built so that it can become a consumer later: a link carries consumer channels by name, as D2 says, and this task adds no mail channel and changes no creel code. In Scope, under Out, the line "Moving creel's machine mail onto peer links; see Open risks." becomes "Moving creel's machine mail onto peer links: a later consumer of the network module, which D2's named channels admit." Under Open risks, the line that begins "The parent's decision names creel's machine mail as a consumer of the network module" is removed.

Rationale: The board entry asks for the module and for joining a farm peer, and nowhere asks for creel's mail to change transport; it has the orchs use creel as it is. The record's Scope already lists the move under Out. The parent's decision in creel mail #8728 lists what the module holds, and machine mail is not in that list: it is named as a consumer beside the farm, which D2's named channels allow. Moving it here would widen the task's scope.

### Added after Discussion (parent, 2026-12-16): F15: later root steps on a farm machine

Decision: Accept D9 as written: the entry's at most once means never for a new peer or a changed approval; a root step runs again only for a package a hub adds after approval, a changed SSH port, or a later lym whose root step changed. Remove the Open risks line that begins 'The entry says root steps run at most once per machine'.

Rationale: Installing an OS package needs root, and PATTERN-gate-farm keeps root out of lym's hands on the farm; a farm lacking a package still serves and names it.

## Constraints

- PATTERN-gate-farm's sandbox, never-root and both-sides-approve clauses keep holding; D8's keys command, which sshd runs as the farm user and never as root, and D9's root steps state how.
- PATTERN-lym-release holds on every channel a release travels, the peer service's included (D16).
- PATTERN-cli-cobra: `lym peer start` and `lym peer join` are cobra commands of `internal/peercli`; the peer service and the keys command are `lym farm` modes run ahead of the root.
- PATTERN-config-layers: `gate.farm.slots` leaves through a move table entry, never by a silent drop.

## Auto-mode assumptions

- D6: the entry's container is read as an unprivileged namespace container.
- D12: a machine that only serves finds peers through the peer service in place of an orch.
- D10: the Windows restart is a task at the operator's logon.
- D14: a farm server's pool is the sum of its peers' caps.
- D9, D13: a hub's OS packages are approved with the hub.

## Open risks

- `peer-watch-relea-followup-e1f1b8` depends on this task and extends D16 to the farm user's server; its body cites `internal/farmserve` paths that D2 moves.
- The live trial note `peer-machines-live-trial` describes the token flow and the peer setup script after each approval; it needs a revision once this lands, which adds D10's check that the logon task sets the port proxy with no prompt.

## Acceptance criteria

- D1: a test in lym reads the module's `go.mod` and fails when it requires any module under `github.com/Knatte18/loomyard` or its path lies under lym's; `tier0`.
- D1, D3: a test lists the module's packages' imports, tests included, and fails on any import under `github.com/Knatte18/loomyard`; `tier0`.
- D2: a test fails when a network-layer package of the module imports a farm-layer package; `tier0`.
- D2: `farmwire`'s route test keeps holding that tier runs reach the farm only from the listener to the server, with the moved packages and the peer service on its allowed list; `tier0`.
- D3: a `tier1` contract test in lym runs the same jobs through lym's job implementation and the module's stand-in and finds the same result frames;
  another builds `hubforge` hubs for each of the stand-in's named fact sets and finds that lym's reader, built on `hubregistry` and `configengine`, returns that set.
- D3: a test in lym finds each of the module's named language fact sets equal to what `cmd/lym` builds from `langtable.Shipped()`,
  and the shipped set naming exactly `langtable.Shipped().FarmLanguages()`,
  and fails when the module's exported toolchain or dependency kind lists differ from `langtable.ToolchainKinds()` or `langtable.DependencyKinds()`;
  a test in the module fails when a kind registry lacks an entry for a kind of those lists; `tier0`.
- D3: the moved `tier1` farm run tests pass through the stand-ins with what they assert unchanged.
- D4: the repository-wide scans fail on a module file that rewrites a JSON record, takes a lock, makes a temp directory or starts a process outside the module's owner for that concern; `tier0`.
- D4: a test fails when the module's `go.mod` requires a version other than the one lym's `go.mod` requires; `tier0`.
- D4, D7: the tier lint, the test-main scan and the testkit scans pass on a module test package that uses the module's counterparts,
  and fail on one that uses neither them nor lym's, and on an `os/exec` import in the module's plain test-support package; `tier0`.
- D5: a scan in the module fails on a test package that does not call the module's test main, or that imports anything building `lym` or starting tmux; `tier0`.
- D5: lym's tiergate test fails when the module's tier variable name differs from `tiergate`'s, and a lym scan fails on a non-test lym file importing the module's test support; `tier0`.
- D6, D8: a `tier1` test logs in to the container's sshd as an approved peer through the keys command and reaches the entry's word `forward`;
  a key the policy does not approve, a revoked peer and a login as another user are refused.
  The keys command runs as the farm user, and each line it prints carries `restrict`, the peer's `permitlisten` ports and the forced command.
- D6: with `newuidmap` absent the sshd tests skip with a reason the farm reruns on the hub's machine; `tier0`.
- D7: `lym gate test` with no target runs a module package's tests, and `lym gate test ./lymnet/<pkg>` runs that package; a `tier1` gate test holds both.
- D7: a farm run of a tree with two Go modules provisions the dependencies both `go.sum` files name; `tier1`.
- D7: the file-length ratchet fails on a module file over 1000 lines; `tier0`.
- D8, D9: an approval on a farm-user machine writes the policy with the peer's public key, rewrites no `authorized_keys` and no setup script,
  and raises no setup revision, as a revoke, keep-off or serve raises none;
  a revoke keeps its ports out of a new approval until the boot, read from a boot id file the test gives,
  differs from the revoke's and from the applied root step's, and on a machine whose root step predates the drop-in until that root step has run;
  a revoked peer that holds an `ssh -N -R` connection open to the container's sshd keeps its port out of a new approval;
  a peer approved again with a new key gets other ports than those the old key's `ssh -N -R` connection holds;
  an entry an earlier build wrote is freed once the drop-in's root step ran and the boot changed since;
  an open `forward` of a revoked peer ends at its next policy recheck; `tier1`.
- D8: a change recorded before the policy directory exists reaches the policy once it does; `tier1`.
- D9: the rendered peer setup script holds no policy and no peer key, installs the farm user's `lym` and checks its keys mode before it writes the drop-in, and never executes a path under the farm user's install directory as root; `tier0`.
- D9, D10: the rendered Windows script holds no hub origin or package, registers the one logon task, ends by running `lym peer start` as the operator's user, removes the tasks earlier setups registered, and its logon task repoints both ports, the discovery port on the tailnet address alone, and runs nothing in the distribution as root; `tier0`.
- D9: a `lym` whose needed setup revision is above the applied one, or whose SSH port differs from the applied one, names `lym peer start`, which prints each root step to run; `tier0`.
- D10, D11: `lym peer start` on a systemd machine writes and enables the units once, with D10's restart policies,
  and changes nothing on a second run, against a recorded `systemctl` boundary;
  it refuses inside a tent, runs under a strand, never changes a recorded mode or `serve off`, and prints the missing root steps; `tier1`.
- D10: beside an own-user server started outside the unit, `lym peer start` enables the unit and does not start it; `tier1`.
- D11: on a farm-user machine, after `lym peer start` the offer names the farm user and the SSH port and the peer setup script is written;
  with no port given, a farm-user machine off WSL records port 22 and one in a WSL distribution records 2222;
  on a WSL distribution with no farm user the first run records port 2222 and no mode, starts nothing and names the Windows script,
  and the next run, with the farm user in place, records farm-user mode and keeps that port; `tier1`.
- D12: two peer services on one test network with a recorded tailnet status meet and each records the other's offer as pending, re-reading a status that had no addresses at start;
  a pending offer grants no lease and leaves an approved entry unchanged, and an offer with no host is recorded with the dialled address; `tier1`.
- D12: the pending caps drop an address's own oldest offer and keep its key, and expiry drops an offer and keeps its key;
  past 256 marked keys the oldest with no pending offer goes, the key of an approved peer or a handed-out token stays,
  and no address evicts another's offer; `tier0`.
- D12: the peer service binds no address outside the tailnet addresses it read, or outside the proxied address in a WSL distribution,
  and off WSL it refuses a connection from an address of another tailnet user or of a tagged peer; `tier0`.
- D13: both machines derive the same pairing code from the two offers, and a changed key changes it, while a pin made by the first yes does not; `tier0`.
- D13: `lym peer approve <machine>` refuses with no terminal, under a strand, in a tent and while two pending offers name the machine;
  with a yes it approves the hubs and packages shown, pins a release key only on a machine that trusts none, and refuses an offer naming another key than the trusted one; `tier1`.
- D14: a farm server serves each peer up to its approved cap, grows its pool when an approval raises the sum and reports it, and a handoff carries no slot count; `tier1`.
- D14: the move table drops `gate.farm.slots` from a hub layer and a machine layer on reconcile; `tier0`.
- D15: `lym peer join` names each side's lacks and the approval on each machine, approves nothing,
  and starts no peer service where no `lym peer start` started one before; `tier1`.
- D16: a test in lym, with `lymbin`, finds that a peer service installs only a verified, newer, probed release and pushes a newer one it holds; `tier1`.
- D17: `lym peer approve --offer <token>` still links two machines with no peer service running; `tier1`.
- Review: D18: `docs/gate-farm.md` describes `lym peer start`, discovery, the pairing code, the root steps run once, the restart and slots from the approval, and drops the per-approval setup reruns and `gate.farm.slots`.
- Review: D18: `docs/overview.md` names the network module and its farm consumer; the glossary and core glossary carry D18's lines.

## PATTERN changes

- `PATTERN-network-module` — adds: Writing network or farm code: in the `lymnet` module, importing no lym package, its network layer never its farm layer; lym reaches it through its API and its two interfaces; each owner a lym rule names has one module counterpart; tests use the module's test main. (test)
- `PATTERN-peer-join` — adds: Joining a peer: discovery only on tailnet addresses, granting nothing; only the operator's yes to `lym peer approve`'s pairing code approves, per hub; farm keys only via sshd's `AuthorizedKeysCommand` for the farm user; a root step never runs a file the farm user can write. (test)
- `PATTERN-file-length` — changes: Writing a production Go file under `internal/`, `cmd/` or `lymnet/`: at most 1000 lines; a file the ratchet lists may only shrink. (test)
- `PATTERN-test-stand-ins` — changes: A stand-in: never for a repository module's state, records, config or output, save `lymnet`'s contract-tested stand-ins for lym; drive that module or move the test. Outside: below the one module reaching it, one per boundary, only recordings, held by a contract test.
- `PATTERN-test-isolation` — changes: Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`; a farm server started only through `lymbin`; in `lymnet`, its counterparts. (test)
- `PATTERN-test-speed` — changes: Writing or running a test: via `lym gate test` by key; one `tiergate.Require` tier (`lymnet`: its tier check), lowest that fits; few broad tests, none redundant, a case's own only if it broke before or is critical; a package within the gate's time budget. (test)

## Notes for the plan writer

- `internal/testkit/lymbin` and `internal/farmlisten`'s tent-peer helper show the re-executed helper-role pattern D5 needs.
- `internal/gatecli` already models a module directory per target set; D7 builds on it.
