## Goal

The lymnet module: its base counterparts, test harness and gate, with the network-layer packages moved in

Takes: The Sketch's decision record. Code facts the record does not state: internal/peerengine (1535 lines, tests 602) imports fsx, lock, lymdirs, shell, state, farmcore and lymrelease; internal/lymrelease (1357, tests 999) imports fsx, lock, logger, lymdirs, lymtemp, proc, standalonestate and state; internal/farmcore (979, tests 621) imports nothing of lym; the farm part of internal/testkit/releasekit imports lymdirs and lymrelease. Outside importers to rewire: peercli, gatecli, machinecli, cmd/lym, viewcli, quarrycli and tools/deploy. internal/impactset runs `go list ./...` from one module dir (derive.go:61, guards.go:137, mains.go:33) and falls back to Whole for a nested-module path (derive.go:70-100); gatecli/scope.go and gomodule.go:135-155 already carry a module dir per target set; farmlisten reads one root go.sum (dependencies.go:37, :104); the scans walk through internal/testkit/scankit from hardcoded Roots (about 18 cmd/lym tests), the os/exec ban is internal/testkit/enforcement_test.go:46, the file-length ratchet cmd/lym/filelength_test.go, the test-main scan cmd/lym/tmuxisolation_test.go; tools/deploy/main.go:152-170 and internal/testkit/lymbin/lymbin.go:88-95 build ./cmd/lym from the root, where the replace resolves.
Delivers: D1 whole: lymnet/ with go.mod at github.com/Knatte18/lymnet, the `go` line equal to lym's, lym's go.mod requiring it at v0.0.0 with a replace, no go.work. D4 whole for the concerns the network layer needs: one owner package each for tolerant JSON records, locks, temp directories, links, file watches, process starts and their logging, git on its tree store and the path names under handed-in base directories, built on the versions lym's go.mod requires; the farm server's slot pool counterpart is lymnet-farm-layer's. D5's test main, tier check and plain test-support package (the farm part of releasekit moved in); the starter package and its helper roles are lymnet-farm-layer's. D7 whole but the starter exemption: lym gate test with no target and with ./lymnet/<pkg> runs module packages, impactset placing a module file, a farm run provisioning every module's go.sum, and every repository-wide scan, the tier lint, test-main scan, testkit scans, owner scans and file-length ratchet among them, covering lymnet with the counterparts as owners. Moves internal/peerengine, internal/lymrelease and internal/farmcore into the module with a tool and rewires them onto the counterparts, and every lym importer onto the module. D18's step for the docs this part makes stale: docs/overview.md's package names for the moved packages. PATTERN-file-length and PATTERN-test-speed.
Exports: The counterpart owner packages, called by the moved peer, release and farmcore packages in this part; the moved packages' existing APIs under their new paths, called by peercli, gatecli, machinecli, cmd/lym, viewcli, quarrycli and tools/deploy in this part; the module's test main and tier check, called by every module test package in this part.

## Scope

The part changes these packages:

- lymnet (about 2600 changed lines)
- internal/impactset (about 200 changed lines)
- internal/gatecli (about 250 changed lines)
- internal/farmlisten (about 120 changed lines)
- cmd/lym (about 400 changed lines)
- internal/testkit (about 60 changed lines)
- internal/testkit/scankit (about 40 changed lines)
- internal/testkit/tiergate (about 30 changed lines)
- internal/machinecli (about 40 changed lines)
- internal/peercli (about 30 changed lines)
- tools/deploy (about 30 changed lines)
- . (about 20 changed lines)
- pattern (about 40 changed lines)
- docs (about 20 changed lines)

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

### Added after Discussion (arbiter, 2026-12-16): creel's machine mail stays on its Slack relay in this task (F14)

Decision: creel's machine mail does not move onto peer links in this task. The network module is built so that it can become a consumer later: a link carries consumer channels by name, as D2 says, and this task adds no mail channel and changes no creel code. In Scope, under Out, the line "Moving creel's machine mail onto peer links; see Open risks." becomes "Moving creel's machine mail onto peer links: a later consumer of the network module, which D2's named channels admit." Under Open risks, the line that begins "The parent's decision names creel's machine mail as a consumer of the network module" is removed.

Rationale: The board entry asks for the module and for joining a farm peer, and nowhere asks for creel's mail to change transport; it has the orchs use creel as it is. The record's Scope already lists the move under Out. The parent's decision in creel mail #8728 lists what the module holds, and machine mail is not in that list: it is named as a consumer beside the farm, which D2's named channels allow. Moving it here would widen the task's scope.

### Added after Discussion (parent, 2026-12-16): F15: later root steps on a farm machine

Decision: Accept D9 as written: the entry's at most once means never for a new peer or a changed approval; a root step runs again only for a package a hub adds after approval, a changed SSH port, or a later lym whose root step changed. Remove the Open risks line that begins 'The entry says root steps run at most once per machine'.

Rationale: Installing an OS package needs root, and PATTERN-gate-farm keeps root out of lym's hands on the farm; a farm lacking a package still serves and names it.

### Added after Discussion (parent, 2026-12-16): Shorter PATTERN-file-length text

Decision: Cut the opening words only; the rule is unchanged.

Rationale: The plan gate puts PATTERN.md 28 bytes past its headroom line; this cut and its pair bring it under.

### Added after Discussion (parent, 2026-12-16): Shorter PATTERN-test-speed text

Decision: Cut the opening words only; the rule is unchanged.

Rationale: The plan gate puts PATTERN.md 28 bytes past its headroom line; this cut and its pair bring it under.

### Added after Discussion (parent, 2026-12-17): F2: farmkit may import the module kit until lymnet-farm-layer moves it

Decision: internal/testkit/farmkit is a temporary exemption from D5's rule that no non-test lym file imports the module's test support. The exemption ends when lymnet-farm-layer moves the kit into the module, and that task removes the exemption constant. Cards 14 and 21 stay as written.

Rationale: The next part of the same Sketch moves the kit, so rewriting peers.go now would be work thrown away a part later. The exemption is named and bounded by one constant that the later part deletes.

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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - importers-vet-skips-cross-module (class design, severity MEDIUM, open in rounds 1)
  - redfirst-nested-module-run-from-root (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D1: a test in lym reads the module's `go.mod` and fails when it requires any module under `github.com/Knatte18/loomyard` or its path lies under lym's; `tier0`.
- D4: the repository-wide scans fail on a module file that rewrites a JSON record, takes a lock, makes a temp directory or starts a process outside the module's owner for that concern; `tier0`.
- D4: a test fails when the module's `go.mod` requires a version other than the one lym's `go.mod` requires; `tier0`.
- D4, D7: the tier lint, the test-main scan and the testkit scans pass on a module test package that uses the module's counterparts,
  and fail on one that uses neither them nor lym's, and on an `os/exec` import in the module's plain test-support package; `tier0`.
- D5: a scan in the module fails on a test package that does not call the module's test main, or that imports anything building `lym` or starting tmux; `tier0`.
- D5: lym's tiergate test fails when the module's tier variable name differs from `tiergate`'s, and a lym scan fails on a non-test lym file importing the module's test support; `tier0`.
- D7: `lym gate test` with no target runs a module package's tests, and `lym gate test ./lymnet/<pkg>` runs that package; a `tier1` gate test holds both.
- D7: a farm run of a tree with two Go modules provisions the dependencies both `go.sum` files name; `tier1`.
- D7: the file-length ratchet fails on a module file over 1000 lines; `tier0`.

## PATTERN changes

- `PATTERN-file-length` — changes: Production Go file under `internal/`, `cmd/` or `lymnet/`: at most 1000 lines; a file the ratchet lists may only shrink. (test) — added after Discussion (parent, 2026-12-16)
- `PATTERN-test-speed` — changes: Tests: via `lym gate test` by key; one `tiergate.Require` tier (`lymnet`: its tier check), lowest that fits; few broad tests, none redundant, a case's own only if it broke before or is critical; a package within the gate's time budget. (test) — added after Discussion (parent, 2026-12-16)
