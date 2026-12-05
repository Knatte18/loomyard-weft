---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Step 4 now drops a RAM-root tmpfs whose findmnt options lack the farm user's uid= right after the pkill, before mkdir, the install -d of the install directory and the chown -R; {ramroot} is no longer an install -d target, and the fstab mount follows with `mountpoint -q || mount`."
  - id: F2
    status: resolved
    answer: "`pkill -u root -f '^{install}/'` matches every command line the start script execs (renderStartScript sets server and previous to absolute paths under the install directory) and the runners a root server started from that binary; the ^ anchor keeps the step's own sh -c line out of the match."
  - id: F3
    status: resolved
    answer: All four sites now say the setup script installs the packages and a farm that lacks one serves without it.
  - id: F4
    status: resolved
    answer: "TestRunnerNamespacesAndMounts reads trees and builds from the runner's /proc/mounts and asserts both masked; with serverFileMasks dropping the stores the grep finds no mount point and the facts read open. Ran it: lym gate test --tier 1 --host local ./internal/farmserve passed TestRunnerNamespacesAndMounts and TestServerReusesItsRAMRoot."
  - id: F5
    status: resolved
    answer: "Merge danger now reads Door one-way, Blast radius farm, which matches the gate.farm.ssh meaning change, the ProvisionState frame change and the farm machine's root-login state."
  - id: F6
    status: resolved
    answer: "ProbeMachine calls probeNotRoot(probes.EffectiveUID()), DefaultProbes sets os.Geteuid, and TestProbeMachineRefusesRoot drives ProbeMachine with uid 0 and 1000, so dropping the call fails the RootIsRefused row."
  - id: F7
    status: resolved
    answer: "Step 3 counts `dpkg-query -W -f='${Package} ${db:Status-Status}\\n'` lines ending in ' installed', deduplicated by sort -u, against the package count, so a config-files package counts as lacking, as readInstalledPackages does."
  - id: F8
    status: resolved
    answer: "serveCommand calls LimitCoreDumps(opts.StandIns), so a production server under a hard limit below 1 exits at once naming the core file size. Through the start script the probe mode reaches the runner first, and its probe error carries the runner's stderr, which names the same cause."
  - id: F9
    status: resolved
    answer: Commit ed756fa03 carries a Loosened-Check trailer naming the dropped refused-resize assertion, and the test now asserts the kept mount and the unapplied size instead.
---

This incremental round checked every prior finding against the code as it stands.
It also ran the changed farmserve tests:
`lym gate test --tier 1 --host local ./internal/farmserve -- -run 'TestRunnerNamespacesAndMounts|TestServerReusesItsRAMRoot|TestProbeMachineRefusesRoot|TestRun$'` passed with 31 passed, 0 failed and 0 skipped.
The log shows `TestRunnerNamespacesAndMounts`, `TestServerReusesItsRAMRoot` and both `TestProbeMachineRefusesRoot` rows passing.

Each focus entry, settled:

- Setup step 4 and a root-mode RAM root: a mounted tmpfs whose `findmnt` options lack `uid=<farm user's uid>` is dropped with `umount -l` before `mkdir`, `install -d` and `chown -R` run.
  The fstab line then mounts a tmpfs the farm user owns.
  Not a defect.
- Step 4's kill: the start script execs `$server` or `$previous`, both absolute paths under the install directory, and a root server's runners run that binary too.
  `^/var/lib/lymfarm/` matches all of them.
  Not a defect.
- The store masks: the namespace test asserts `trees=masked` and `builds=masked` from the runner's own mount table, and the install directory is empty, as are `CapEff` and `CapAmb`.
  The `PATTERN-gate-farm` clause, that the namespace tests hold both the masks and the capabilities, holds as written.
- Package-install wording at `internal/gateslot/doc.go`, `internal/farmserve/language.go`, `docs/languages.md` and `internal/farmlisten/state.go`: none still says the farm installs a package it lacks.
- Merge danger: one-way with blast radius `farm` matches the diff.
- `ProbeMachine`'s never-root check: `TestProbeMachineRefusesRoot` fails once the call is dropped.
- Step 3: a package left with its config files alone reads `config-files` and counts as lacking.
- Hard core limit: the production server fails at start naming the core file size.
- `TestServerReusesItsRAMRoot`: the dropped resize assertion is named by ed756fa03's trailer, and the expected-entries change by 9768784a8's.

## Rejected

- `_lym/landing/summary.md` still claims a store-mask row in `TestRun` and names the root-refusal test `TestProbeNotRoot`.
  The F4 and F6 fixes removed the first and renamed the second to `TestProbeMachineRefusesRoot`.
  A stale claim in the description is below BLOCKING, and the summary is not among this round's changed files, so it is not raised here.
- `internal/farmlisten/state.go:142` says `Provisioned` is set once the farm holds the packages the hub's runs need, while a farm lacking a package is now provisioned.
  That line lies outside the changed hunk and is not BLOCKING.
- `farmToolPackages` in `internal/gatecli/farmssh.go` lists `git` and `tmux` beside farmserve's own `gitPackage` and `tmuxPackage` constants.
  A LOW duplication, not raisable in an incremental round.
- Step 4 waits a fixed `sleep 2` after `pkill`.
  A root server slower to exit keeps the install directory's lock, and the farm user's first start is then refused with a `kill` way forward the farm user cannot follow.
  The script runs again at every logon, so this is a LOW edge, not BLOCKING.
