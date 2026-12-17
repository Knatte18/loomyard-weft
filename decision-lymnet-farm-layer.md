## Goal

The lymnet farm layer: the farm server, listener and runner moved in behind the job interface and language facts

Takes: The Sketch's decision record and lymnet-module-base's module, counterparts, test main, tier check and plain test-support package. Code facts the record does not state: internal/farmserve (12258 lines, tests 9506) imports gaterun (trim.go, namespace_linux.go, serve.go, runner.go), gateslot (runner.go), langtable (six files) and base packages; internal/farmlisten (6683, tests 4654) imports configengine, gaterun and gateslot in run.go and langtable in eight files; internal/farmwire (1775, tests 1050) imports langtable in runmessages.go and dependency.go; internal/testkit/farmkit (579) imports langtable. TestKindRegistries_CoverEveryDeclaredKind sits in farmlisten/language_test.go:12 and farmserve/language_test.go:68 (gatecli's copy stays); the route test is TestFarmRunRoute in farmwire/route_enforcement_test.go:36; cmd/lym/farm.go dispatches the farm modes ahead of cobra (farmModeArgs :77, runFarm :186).
Delivers: D2's layer split: farmwire, farmlisten, farmserve, farmkit and farmcore's farm decisions placed in the network and farm layers, the network layer never importing the farm layer (peerengine's import of farmcore resolved), the CLI packages and gateslot's hub side staying in lym; the route test's allowed list for the moved packages (the peer service's admission is peer-service-pairing's). D3's job interface built by cmd/lym on gaterun.Attempt, its stand-in in the starter package and the contract half that compares result frames; the language facts as plain data by kind, the farm layer's exported kind lists and their tier0 tests, the named language fact sets in the plain test-support package and their contract test in lym; plain start data for base dirs, settings, machine name, lym path and boot id file. The hub facts reader, its stand-in and its contract half are peer-service-pairing's, since the peer service is its one production caller. D4's slot-pool counterpart. D5's starter package and the re-executed helper roles that replace lymbin.StartFarm for module tests, with D7's testkit scan exempting the starter alone and failing on a test-support package that imports it. D6 whole: the namespace container with a real sshd, tested against the SSH entry, forced command, permitlisten and reverse forward through today's authorized_keys lines. Moves the packages with a tool and rewires cmd/lym, gatecli, gateslot, hubview, viewcli and lymbin. PATTERN-network-module, PATTERN-test-stand-ins and PATTERN-test-isolation, whose module counterparts are complete once the starter package and helper roles land here.
Exports: The job interface, implemented by cmd/lym and called by the farm runner in this part; the farm layer's kind lists and the language-facts type, built by cmd/lym from langtable.Shipped() and read by the kind registries in this part; the server, runner, listener and entry entry points, called by cmd/lym's farm modes and gatecli in this part; the starter package and the sshd container, called by module tests in this part.

## Scope

The part changes these packages:

- lymnet (about 3000 changed lines)
- cmd/lym (about 450 changed lines)
- internal/gatecli (about 150 changed lines)
- internal/gateslot (about 80 changed lines)
- internal/hubview (about 40 changed lines)
- internal/viewcli (about 20 changed lines)
- internal/testkit/lymbin (about 40 changed lines)
- . (about 10 changed lines)
- pattern (about 30 changed lines)

## Decisions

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

### Added after Discussion (arbiter, 2026-12-16): creel's machine mail stays on its Slack relay in this task (F14)

Decision: creel's machine mail does not move onto peer links in this task. The network module is built so that it can become a consumer later: a link carries consumer channels by name, as D2 says, and this task adds no mail channel and changes no creel code. In Scope, under Out, the line "Moving creel's machine mail onto peer links; see Open risks." becomes "Moving creel's machine mail onto peer links: a later consumer of the network module, which D2's named channels admit." Under Open risks, the line that begins "The parent's decision names creel's machine mail as a consumer of the network module" is removed.

Rationale: The board entry asks for the module and for joining a farm peer, and nowhere asks for creel's mail to change transport; it has the orchs use creel as it is. The record's Scope already lists the move under Out. The parent's decision in creel mail #8728 lists what the module holds, and machine mail is not in that list: it is named as a consumer beside the farm, which D2's named channels allow. Moving it here would widen the task's scope.

### Added after Discussion (parent, 2026-12-16): F15: later root steps on a farm machine

Decision: Accept D9 as written: the entry's at most once means never for a new peer or a changed approval; a root step runs again only for a package a hub adds after approval, a changed SSH port, or a later lym whose root step changed. Remove the Open risks line that begins 'The entry says root steps run at most once per machine'.

Rationale: Installing an OS package needs root, and PATTERN-gate-farm keeps root out of lym's hands on the farm; a farm lacking a package still serves and names it.

### Added after Discussion (parent, 2026-12-17): Shorten PATTERN-language-table for headroom

Decision: Shorten the entry to the plan's proposed text; card 19 moves any detail its background file lacks there.

Rationale: The declared entries grow PATTERN.md by 431 bytes past the headroom line; the cut drops only wording its background file holds.

### Added after Discussion (parent, 2026-12-17): Shorten PATTERN-lym-files for headroom

Decision: Shorten the entry to the plan's proposed text; card 19 moves any detail its background file lacks there.

Rationale: Headroom for the declared entries; the cut drops only wording its background file holds.

### Added after Discussion (parent, 2026-12-17): Shorten PATTERN-gate-farm for headroom

Decision: Shorten the entry to the plan's proposed text; card 19 moves any detail its background file lacks there.

Rationale: Headroom for the declared entries; the cut drops only wording its background file holds.

### Added after Discussion (parent, 2026-12-17): Shorten PATTERN-fabric-boundary for headroom

Decision: Shorten the entry to the plan's proposed text; card 19 moves any detail its background file lacks there.

Rationale: Headroom for the declared entries; the cut drops only wording its background file holds.

### Added after Discussion (parent, 2026-12-17): Shorten PATTERN-run-records for headroom

Decision: Shorten the entry to the plan's proposed text; card 19 moves any detail its background file lacks there.

Rationale: Headroom for the declared entries; the cut drops only wording its background file holds.

### Added after Discussion (parent, 2026-12-17): Shorten PATTERN-github-auth for headroom

Decision: Shorten the entry to the plan's proposed text; card 19 moves any detail its background file lacks there.

Rationale: Headroom for the declared entries; the cut drops only wording its background file holds.

### Added after Discussion (parent, 2026-12-17): Shorten PATTERN-config-layers for headroom

Decision: Shorten the entry to the plan's proposed text; card 19 moves any detail its background file lacks there.

Rationale: Headroom for the declared entries; the cut drops only wording its background file holds.

### Added after Discussion (parent, 2026-12-17): Shorten PATTERN-pair-remote for headroom

Decision: Shorten the entry to the plan's proposed text; card 19 moves any detail its background file lacks there.

Rationale: Headroom for the declared entries; the cut drops only wording its background file holds.

### Added after Discussion (parent, 2026-12-17): Boot id file path stays out of this part

Decision: This part hands in no boot id file path at start; the peer service's part (peer-service-pairing) adds it with its first reader.

Rationale: No code this part moves reads a boot id; its one reader is internal/proc, so the field would have no reader. The narrower reading.

### Added after Discussion (parent, 2026-12-17): Farm lease client moves into the module

Decision: internal/gateslot/farmlease.go, the client of the farm listener's socket, moves into the module beside the listener; gateslot keeps its pool, chooser and config as the hub side. Update pattern/PATTERN-gate-farm.md, which says gateslot holds the lease and talks to the listener.

Rationale: The moved tests lease through this client and cannot import it from lym; moving one file beside the listener it speaks to is narrower than a fourth stand-in, and the client speaks the listener's protocol rather than choosing slots for the hub.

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

## Acceptance criteria

- D1, D3: a test lists the module's packages' imports, tests included, and fails on any import under `github.com/Knatte18/loomyard`; `tier0`.
- D2: a test fails when a network-layer package of the module imports a farm-layer package; `tier0`.
- D3: a test in lym finds each of the module's named language fact sets equal to what `cmd/lym` builds from `langtable.Shipped()`,
  and the shipped set naming exactly `langtable.Shipped().FarmLanguages()`,
  and fails when the module's exported toolchain or dependency kind lists differ from `langtable.ToolchainKinds()` or `langtable.DependencyKinds()`;
  a test in the module fails when a kind registry lacks an entry for a kind of those lists; `tier0`.
- D3: the moved `tier1` farm run tests pass through the stand-ins with what they assert unchanged.
- D6: with `newuidmap` absent the sshd tests skip with a reason the farm reruns on the hub's machine; `tier0`.

## PATTERN changes

- `PATTERN-network-module` — adds: Writing network or farm code: in the `lymnet` module, importing no lym package, its network layer never its farm layer; lym reaches it through its API and its two interfaces; each owner a lym rule names has one module counterpart; tests use the module's test main. (test)
- `PATTERN-test-stand-ins` — changes: A stand-in: never for a repository module's state, records, config or output, save `lymnet`'s contract-tested stand-ins for lym; drive that module or move the test. Outside: below the one module reaching it, one per boundary, only recordings, held by a contract test.
- `PATTERN-test-isolation` — changes: Testing package: hermetic git and `tmuxkit.Main`; shared support in one `internal/testkit/<kit>/`; a read-only or unreadable directory via `permkit.Chmod`; hub fixtures via `hubforge`; a farm server started only through `lymbin`; in `lymnet`, its counterparts. (test)
- `PATTERN-language-table` — changes: Choosing behaviour by a hub's language: only `langtable`'s rows; code only behind a declared kind, in one registry per concern that covers every kind; no row's file-name literal or named glyph alphabet elsewhere. (test) — added after Discussion (parent, 2026-12-17)
- `PATTERN-lym-files` — changes: Placing a file, temp dir, lock or link: tracked under `_lym`; cache under `.lym`; machine-wide and session-unreachable state under the user state dir; names only in `lymdirs`; temp via `lymtemp`; locks via `lock`, links via `fslink`. (test) — added after Discussion (parent, 2026-12-17)
- `PATTERN-gate-farm` — changes: Peer tier runs: only `farmlisten` to `farmserve` over `farmwire`, both machines approving the hub; only the run's inputs travel; RAM and loopback only, no `/run`, vsock or root; forced-command logins; home masked; own-user: subuids. (test) — added after Discussion (parent, 2026-12-17)
- `PATTERN-fabric-boundary` — changes: Running git on warp or weft: only `internal/fabricengine`, in-process; destroying only in `destroy.go`, gc and expiry only in `housekeeping.go`, the board branch's rewrite only in `boltsquash.go`; hub writes via a hub `os.Root`. (test) — added after Discussion (parent, 2026-12-17)
- `PATTERN-run-records` — changes: Writing a run's friction note, usage or project record: only its one writer; findings, ask answers, fixer records and reports, landing record and index row are tracked. (test) — added after Discussion (parent, 2026-12-17)
- `PATTERN-github-auth` — changes: Calling GitHub: auth and gh only via internal/githubclient; issues only via lym selfreport create; pull requests and `internal/pullrequest` only in PR-Review, Finalize, `lym beam pr`, `lym beam ready` and pair teardown; no beam verb merges. (test) — added after Discussion (parent, 2026-12-17)
- `PATTERN-config-layers` — changes: Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, run by `hubreconcile`; a per-task setting is read only via `dobbyengine`'s lookup. — added after Discussion (parent, 2026-12-17)
- `PATTERN-pair-remote` — changes: Record pushes, pair teardown, tag deletion: hub-round background push per repo on milestone or max age, records then code, yielding only to Bolt holds; only locked `pairteardown` tears down; only housekeeping expires archive tags. (test) — added after Discussion (parent, 2026-12-17)
