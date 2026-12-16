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
- Moving creel's machine mail onto peer links; see Open risks.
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
base directories, settings values, language rows' farm facts by kind, the machine name and the `lym` binary's path.
The module imports nothing under `github.com/Knatte18/loomyard`, and its `go.mod` requires no lym module.
The module's tests drive the job interface through a stand-in in the module's test support that runs a job's commands directly;
a contract test in lym runs the same jobs through the stand-in and through lym's job implementation and compares their result frames.

Rationale: the entry asks for a small job interface the gate side implements and the compiler holding the boundary.
Hub facts change while the peer service runs, so they are read, not handed in once.
Handing settings and rows as data keeps `configengine` and `langtable` the sole readers of config and rows, as PATTERN-config-layers and PATTERN-language-table require.
The module cannot run `gaterun`, so its tests need the stand-in, which PATTERN-test-stand-ins allows once the change below names it.

### D4 — The module owns its own base concerns

Where a lym PATTERN entry names one lym package as the sole owner of a concern the module needs,
the module has one owner package of its own for that concern, and no other module package does it:
JSON records rewritten tolerantly, locks, temp directories, links, file watches, process starts and their logging, git on its tree store, the farm server's slot pool, and the path names under the base directories lym hands in.
Each keeps the lym rule's contract, such as never refusing an unknown key in a record.
The module uses the standard library and third-party modules lym already requires, at the versions lym's `go.sum` holds.
PATTERN-network-module (new) states the rule once; the lym entries stay as they are.

Rationale: the module cannot import `internal/state`, `internal/lock`, `internal/lymtemp`, `internal/fslink`, `internal/fswatch`, `internal/logger`, `internal/gitexec`, `internal/gateslot` or `internal/lymdirs`.
Moving those packages into the module would make lym's base a part of its network module.
One counterpart per concern keeps every rule's single owner inside each module.

### D5 — The module's own test harness

Every test package of the module calls the module's test main, which does what lym's `tmuxkit.Main` does short of tmux:
a private run directory for `TMPDIR` and the state directory variables, hermetic git, removal after the run, the leftover-process scan and the positional-argument refusal.
Its tier check reads the same tier variable `tiergate.Require` reads, and lym's tiergate tests pin that the two names are equal.
A test that needs a farm server, runner, keys or entry process re-executes its own test binary in a helper role, chosen by an environment variable,
through the module's entry points; no module test builds `lym`.
Shared module test support, today's `internal/testkit/farmkit` and the farm part of `internal/testkit/releasekit`, moves into one test-support package of the module.
lym's tests may import it; no non-test lym file does.
Tests of `cmd/lym`'s wiring of the farm modes stay in lym with `lymbin`.

Rationale: a separate module cannot import `internal/testkit`.
`farmserve`'s binary-driven tests start `lym farm …` only to reach the server and runner entry points, which the module will export.
`internal/testkit/lymbin`'s helper roles and `internal/farmlisten`'s tent-peer helper are the precedent for a re-executed test binary.

### D6 — A real sshd in a namespace container

The module's test support runs a real `sshd` in an unprivileged user, mount and network namespace with its own root.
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
Every repository-wide scan that holds a PATTERN rule over lym's files covers the module's tree too, applying D4's counterparts as owners;
the file-length ratchet covers it.

Rationale: from the root, `./...` omits a nested module's packages with or without a `go.work`,
`internal/gatecli` documents that a wildcard holds no package of a nested module,
and `internal/impactset` falls back to the whole tier for a file of a nested module.
Without this the module's tests would never run in a gate.
`internal/farmlisten`'s Go provisioning reads one `go.sum`, and the module's selected versions may differ from the root's.

### D8 — sshd asks lym for the farm user's keys

On a farm-user machine, the root step writes sshd's drop-in with `AuthorizedKeysCommand` and `AuthorizedKeysCommandUser` inside a `Match User` block for the farm user alone.
The command is a root-owned wrapper on a root-owned path that the root step writes.
The wrapper exits with no output unless its login-user argument is the farm user, and only then runs the farm user's `lym` in a new farm mode that prints the key lines.
It prints a line only for each peer the policy approves:
`restrict`, the peer's `permitlisten` ports and the forced command `lym farm entry <peer>`, as the peer setup script writes them today.
The policy lives in a directory the root step gives to the operator, readable by the farm user;
`lym peer approve`, `revoke`, `serve` and `keep-off` write it there directly.
A write refused there, as on a machine whose policy directory an older root step made root-owned, names the root step.
A revoke frees its peer's pinned ports at once, since the keys command reads the policy at each login; the setup revision no longer gates it.
The root step leaves the farm user's `authorized_keys` empty and root-owned.
Own-user mode keeps writing its link line into the operator's own `authorized_keys`, which needs no root.

Bound: the farm user's `lym` decides which keys may log in as the farm user and no other account,
since sshd asks the command for that user alone and the wrapper checks the user again.
A compromised farm user can admit a key to its own account alone, which it already holds.
The farm user cannot write the policy.

Rationale: the entry asks that a new peer need no root step.
sshd(8) runs `AuthorizedKeysCommand` as `AuthorizedKeysCommandUser` and requires the command's path to be root-owned and not group or world-writable,
which D6's experiment showed it enforces; sshd_config(5) lets a `Match User` block set both keys.

### D9 — Root steps run once per machine, and never run the farm user's binary

A machine's root steps are the Windows farm setup script and the peer setup script in the distribution.
The farm machine's own `lym` writes both, and the hub side stops writing the Windows script.
The Windows script carries no hub data, is named `lym-farm-setup.cmd` so an older script's task cleanup never matches it,
and is reached from Windows at the distribution's `\\wsl.localhost\<distro>\…` path; `lym peer start` also prints it.
The peer setup script installs the operator's `lym` as the farm user's server, checks as the farm user that its keys mode answers,
and only then writes D8's drop-in, so a farm user's `lym` without the keys mode never locks the peers out.
Each script records the revision it carries; a `lym` whose setup needs a later revision names the root step and its command.
The script reruns only for a new revision and for an approved package the machine lacks.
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
The task points the SSH port and the discovery port (D12) at WSL's current NAT address, on the host's addresses as today and its tailnet address,
refreshes their firewall rules, and opens the minimized `lymfarm SSH` window that keeps the distribution running.
It runs nothing inside the distribution as root.
On a Linux machine with systemd, `lym peer start` writes and enables a user unit for the peer service and, in own-user mode, one for the farm server,
and enables lingering for the operator's user.
Once a unit exists, `lym peer start` and `lym machine start` start that process only through it.
A farm user's server comes back as today: the first gate call that finds no farm connected starts it over SSH.

Bound: a Windows farm that reboots to the sign-in screen serves nothing until the operator signs in.
A machine where lingering is refused names `loginctl enable-linger <user>` as a root step, once.
The units' processes run outside every lym session's memory caps, like lym's other machine-wide processes, and bound themselves as the farm server does.

Rationale: the seen setup needed the farm started by hand after a reboot; nothing in lym starts it today.
WSL2's NAT address changes at each boot, and the setup script points the port at the address it read, so the proxy must be refreshed at each logon.
A task at logon starts the per-user WSL distribution without storing the operator's password.

### D11 — `lym peer start` is the one start step

`lym peer start` readies a machine to link and serve:
on its first run it records the serving mode, own-user when the machine has no farm user and farm-user otherwise;
it writes the restart of D10, starts the peer service and, in own-user mode, the farm server, which runs its start probes.
It prints each root step the machine still lacks with its command, and nothing else to do.
Run again, it changes nothing that already holds, and it never changes a recorded serving mode or a `serve off`.
It runs under a strand, so an orch can take it, and refuses inside a tent.
`lym machine start` starts the peer service too once `lym peer start` has run.

Bound: it grants nothing: no peer, hub or slot comes from it, and it opens no port off the tailnet.
Under a strand it only starts what the operator's record already allows.

Rationale: the entry asks for one start step and lets the orchs start the farm.

### D12 — Discovery on the tailnet

The peer service is a long-lived process of the operator's user, a `lym farm` mode, started by `lym peer start`.
On a machine with `tailscale`, it reads its tailnet addresses and peers from `tailscale status --json`, again each minute and whenever the read failed,
listens on a named port on those addresses alone, and dials that port on each online peer of the same tailnet user.
In a WSL distribution, which cannot run the Windows host's `tailscale`, it listens on the distribution's address that D10's port proxy reaches and dials no one:
the other machine dials the host's tailnet address.
Two services that meet exchange offers, the public data a `lympeer1.` token holds,
with the hubs D3's reader returns and each hub's OS packages.
Each side records the other's offer as pending, making a key for that peer when it has none.
A link stays open only between approved peers.

Bound: a pending offer grants nothing and never changes an approved peer's entry;
an offer under an approved peer's name with other keys waits as pending for a new approval.
Pending offers are capped at a named count and expire after a named age, and an expired offer removes the key made for it.
Only tailnet members reach the service, and only they learn a machine's hub origins.
A WSL farm answers any tailnet member its port proxy lets in.
A machine without `tailscale` runs no discovery and keeps the token flow.

Rationale: a machine that only serves has no hub and no orch, so finding a peer cannot rest on the orchs.
The entry wants machines on one tailnet to find each other with no further step.
The documented farm joins its Windows host to the tailnet and runs its distribution under NAT with interop off, per `docs/gate-farm.md`.

### D13 — Approval by pairing code

`lym peer approve <machine>` with no `--offer` takes the pending offer for that machine.
It shows the pairing code, the hubs the approval opens by origin, the slot cap, each hub's OS packages
and, when this machine trusts no release key, the peer's release key, which the same yes pins.
It asks for one yes on the terminal and refuses with no terminal.
The pairing code is derived from both machines' offers, including both keys and both release keys, so both machines show the same code.
An offer may carry no release key, from a machine that trusts none; `lym peer offer` and discovery no longer refuse there.
`--offer <token>` keeps the manual path, and `--hubs` and `--slots` keep their meaning.
The refusals inside a tent and under a strand stay.
A hub added later asks for its own approval of that hub the same way.

Bound: a machine trusts no release key when it holds neither a pin nor a release key of its own;
only such a machine pins on the yes.
An offer whose release key differs from the key this machine trusts is refused as today.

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
It reads the peer service's state for that machine, says what each side lacks, the root steps among it, and starts the peer service here when it is down.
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
- **pairing code**: the short code both machines show for one approval, derived from both machines' offers, that the operator checks before the yes. Never: PIN, token.
- **peer service**: the operator's process on a machine that finds tailnet peers, exchanges offers and carries releases between linked machines. Never: daemon, agent.

`peer service` and `pairing code` also get a line in the core glossary.

Rationale: lym's words section asks for a glossary line for each term the design adds.

## Constraints

- PATTERN-gate-farm's sandbox, never-root and both-sides-approve clauses keep holding; D8's keys command and D9's root steps state how.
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

- The parent's decision names creel's machine mail as a consumer of the network module; this record keeps it on its Slack relay and only makes the link carry named channels. Whether machine mail moves onto peer links in this task is the parent's call.
- The entry says root steps run at most once per machine; D9 needs another root step for a package a hub adds after its approval. Whether that is acceptable is the parent's call.
- `peer-watch-relea-followup-e1f1b8` depends on this task and extends D16 to the farm user's server; its body cites `internal/farmserve` paths that D2 moves.
- The live trial note `peer-machines-live-trial` describes the token flow and the peer setup script after each approval; it needs a revision once this lands.

## Acceptance criteria

- D1: a test in lym reads the module's `go.mod` and fails when it requires any module under `github.com/Knatte18/loomyard` or its path lies under lym's; `tier0`.
- D1, D3: a test lists the module's packages' imports, tests included, and fails on any import under `github.com/Knatte18/loomyard`; `tier0`.
- D2: a test fails when a network-layer package of the module imports a farm-layer package; `tier0`.
- D2: `farmwire`'s route test keeps holding that tier runs reach the farm only from the listener to the server, with the moved packages and the peer service on its allowed list; `tier0`.
- D3: a `tier1` contract test in lym runs the same jobs through lym's job implementation and the module's stand-in and finds the same result frames.
- D3: the moved `tier1` farm run tests pass through the stand-in with what they assert unchanged.
- D4: the repository-wide scans fail on a module file that rewrites a JSON record, takes a lock, makes a temp directory or starts a process outside the module's owner for that concern; `tier0`.
- D5: a scan in the module fails on a test package that does not call the module's test main, or that imports anything building `lym` or starting tmux; `tier0`.
- D5: lym's tiergate test fails when the module's tier variable name differs from `tiergate`'s, and a lym scan fails on a non-test lym file importing the module's test support; `tier0`.
- D6, D8: a `tier1` test logs in to the container's sshd as an approved peer through the keys command and reaches the entry's word `forward`;
  a key the policy does not approve, a revoked peer and a login as another user are refused.
- D6: with `newuidmap` absent the sshd tests skip with a reason the farm reruns on the hub's machine; `tier0`.
- D7: `lym gate test` with no target runs a module package's tests, and `lym gate test ./lymnet/<pkg>` runs that package; a `tier1` gate test holds both.
- D7: a farm run of a tree with two Go modules provisions the dependencies both `go.sum` files name; `tier1`.
- D7: the file-length ratchet fails on a module file over 1000 lines; `tier0`.
- D8: an approval on a farm-user machine writes the policy and rewrites no `authorized_keys` and no setup script, and a revoke frees its ports at once; `tier1`.
- D9: the rendered peer setup script installs the farm user's `lym` and checks its keys mode before it writes the drop-in, and never executes a path under the farm user's install directory as root; `tier0`.
- D9, D10: the rendered Windows script holds no hub origin or package, registers the one logon task, removes the tasks earlier setups registered, and its logon task repoints both ports and runs nothing in the distribution as root; `tier0`.
- D9: a `lym` whose needed setup revision is above the applied one names the root step and its command; `tier0`.
- D10, D11: `lym peer start` on a systemd machine writes and enables the units once and changes nothing on a second run, against a recorded `systemctl` boundary;
  it refuses inside a tent, runs under a strand, never changes a recorded mode or `serve off`, and prints the missing root steps; `tier1`.
- D12: two peer services on one test network with a recorded tailnet status meet and each records the other's offer as pending, re-reading a status that had no addresses at start;
  a pending offer grants no lease and leaves an approved entry unchanged; `tier1`.
- D12: the pending cap and expiry drop the oldest and the expired offers with their keys; `tier0`.
- D12: the peer service binds no address outside the tailnet addresses it read, or outside the proxied address in a WSL distribution; `tier0`.
- D13: both machines derive the same pairing code from the two offers, and a changed key changes it; `tier0`.
- D13: `lym peer approve <machine>` refuses with no terminal, under a strand and in a tent;
  with a yes it approves the hubs and packages shown, pins a release key only on a machine that trusts none, and refuses an offer naming another key than the trusted one; `tier1`.
- D14: a farm server serves each peer up to its approved cap, grows its pool when an approval raises the sum and reports it, and a handoff carries no slot count; `tier1`.
- D14: the move table drops `gate.farm.slots` from a hub layer and a machine layer on reconcile; `tier0`.
- D15: `lym peer join` names each side's lacks and the approval on each machine, and approves nothing; `tier1`.
- D16: a peer service installs only a verified, newer, probed release and pushes a newer one it holds; `tier1`.
- D17: `lym peer approve --offer <token>` still links two machines with no peer service running; `tier1`.
- Review: D18: `docs/gate-farm.md` describes `lym peer start`, discovery, the pairing code, the root steps run once, the restart and slots from the approval, and drops the per-approval setup reruns and `gate.farm.slots`.
- Review: D18: `docs/overview.md` names the network module and its farm consumer; the glossary and core glossary carry D18's lines.

## PATTERN changes

- `PATTERN-network-module` — adds: Writing network or farm code: in the `lymnet` module, importing no lym package, its network layer never its farm layer; lym reaches it through its API and its two interfaces; each owner a lym rule names has one module counterpart; tests use the module's test main. (test)
- `PATTERN-peer-join` — adds: Joining a peer: discovery only on tailnet addresses, granting nothing; only the operator's yes to `lym peer approve`'s pairing code approves, per hub; farm keys only via sshd's `AuthorizedKeysCommand` for the farm user; a root step never runs a file the farm user can write. (test)
- `PATTERN-file-length` — changes: Writing a production Go file under `internal/`, `cmd/` or `lymnet/`: at most 1000 lines; a file the ratchet lists may only shrink. (test)
- `PATTERN-test-stand-ins` — changes: A stand-in: never for a repository module's state, records, config or output; drive that module or move the test there. Outside: below the one module reaching it, one per boundary, only recordings, held by a contract test, as the `lymnet` job stand-in is.

## Notes for the plan writer

- `internal/testkit/lymbin` and `internal/farmlisten`'s tent-peer helper show the re-executed helper-role pattern D5 needs.
- `internal/gatecli` already models a module directory per target set; D7 builds on it.
