---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:225
    summary: "Setup step 4 runs `install -d -o {user} ... {ramroot}` before its ownership check, so `find {ramroot} -maxdepth 0 -user {user}` always matches and the remount never runs; a root-paired farm keeps the old root server's tmpfs, whose root-owned trees/builds and lymfarm-run-owned gocache the farm user's server cannot use."
    fix: "In farmSetupScript's step 4 line (the `wsl -u root -e sh -c` line after `rem 4.`), handle the RAM root before anything chowns it. Remove `{ramroot}` from the `install -d -o {user} -g {user} -m 0700 {install} {ramroot}` call. Right after the pkill, insert `if mountpoint -q {ramroot} && ! findmnt -no OPTIONS {ramroot} | grep -qw uid=$(id -u {user}); then umount -l {ramroot}; fi; mkdir -p {ramroot};`. Keep the fstab append. Replace the trailing `if mountpoint -q {ramroot}; then find ... else mount {ramroot}; fi` with `mountpoint -q {ramroot} || mount {ramroot}`. A tmpfs that lacks the farm user's uid= option, as the root-mode server mounted it, is then dropped and replaced by the fstab mount, whose root the farm user owns. Keep TestRenderFarmSetupScript's want list passing; its fstab substrings are unchanged. Unverified: that findmnt is on the farm distribution (util-linux, part of Ubuntu's base) and that tmpfs lists uid= in its options when uid is not 0. The script has not been run on a WSL farm."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:225
    summary: "`pkill -u root -x lymfarm` misses a root farm server started as `lymfarm.previous` (comm `lymfarm.previou`), so it keeps the install directory's lock and takes the farm user's pairing over its now farm-user-owned handoff socket, and the farm keeps running as root."
    fix: "In farmSetupScript's step 4 line, replace `pkill -u root -x lymfarm && sleep 2 || true` with `pkill -u root -f '^{install}/' && sleep 2 || true`, which matches every server the start script execs from the install directory by its command line. The start script sets `server` and `previous` to absolute paths under the install directory (pair.go renderStartScript) and runs `exec \"$binary\" ...`. Unverified: that a server restarted into an update by restartAs also carries an absolute path under the install directory as argv[0]."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/gateslot/doc.go:129
    summary: "Four sites still say the farm installs packages it lacks, which the diff removed: internal/gateslot/doc.go:129, internal/farmserve/language.go:158 (systemPackages doc), docs/languages.md:67 and internal/farmlisten/state.go:145 (a down cause of a package it failed to install)."
    fix: "Reword each site to the new behaviour. internal/gateslot/doc.go:129: the farm machine's setup script, which `lym gate farm pair` writes, installs them, and a farm that lacks one serves without it. internal/farmserve/language.go:158: `systemPackages` returns the packages the farm machine's setup script installs for a hub whose farm runs the language. docs/languages.md:67: `system_packages` are the OS packages the farm machine's setup script installs for a hub whose farm runs the language. internal/farmlisten/state.go:145: replace `a package it failed to install` with the causes provision still returns: a git or tmux below lym's floor, or a toolchain it could not keep."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmserve/namespace_integration_linux_test.go:56
    summary: "No run-level test shows the tree and build stores masked. TestRunnerNamespacesAndMounts asserts only the install directory, the ServerFileMasks_* subtests in TestRun check only the helper's return value, and pattern/PATTERN-gate-farm.md claims the namespace tests hold the store masks too."
    fix: "In TestRunnerNamespacesAndMounts, before the run starts, write a sentinel file into the test server's `<RAM root>/builds`. Add `echo \"trees=$(ls -A '<RAM root>/trees')\"` and `echo \"builds=$(ls -A '<RAM root>/builds')\"` to the commands, and add `\"trees\": \"\", \"builds\": \"\"` to `want`. Then delete the two `ServerFileMasks_` subtests from TestRun in internal/farmserve/serve_test.go and the `ServerFileMasks` line from internal/farmserve/export_test.go. pattern/PATTERN-gate-farm.md's clause is then true as written. Unverified: the name of the test's RAM-root path (the server takes `-test-root <dir>` and puts the root at `<dir>/ram`), and that the tree store holds the hub's directory by the time the commands run. Seed a sentinel in trees too if it does not. Unverified as well that the new facts fail once serverFileMasks drops the stores."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "Merge danger calls the door two-way, but the diff changes what `gate.farm.ssh` means: it was the destination as root, it is now the destination as the farm user, and existing `ssh://root@...` values are refused. It also changes the ProvisionState frame another lym build's listener reads, and the farm machine's state the new setup script writes, root login off and root key removed, does not come back with a revert."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the line `**Door:** two-way` to `**Door:** one-way`. Leave `**Blast radius:** farm` as it is."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/farmserve/probe.go:94
    summary: "TestProbeNotRoot calls the probeNotRoot helper with literal uids, so dropping `probeNotRoot(os.Geteuid())` from ProbeMachine, the board entry's never-root guard, fails no test."
    fix: "Add a field to farmserve.Probes that reads the effective uid, such as `EffectiveUID func() int`. Set it to os.Geteuid in DefaultProbes, and have ProbeMachine call `probeNotRoot(probes.EffectiveUID())`. Then rewrite TestProbeNotRoot to call ProbeMachine with that field returning 0 and assert an error naming lymdirs.FarmUserName. Drop the ProbeNotRoot export from export_test.go. Unverified: that every Probes value outside DefaultProbes is built from DefaultProbes (cmd/lymfarm serveOptions and the test helpers), and that ProbeMachine can run at tier 0 with no runner binary, since its namespace probe execs opts.RunnerBinary. If it cannot, keep the helper test and accept the gap."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmssh.go:220
    summary: "Setup step 3 skips the install when `dpkg -s {packages}` exits 0, which dpkg also does for a package left only with its config files, so such a package is never installed, while the farm's readInstalledPackages counts it as lacking on every provision."
    fix: "In farmSetupScript's step 3 line, replace `dpkg -s {packages} >/dev/null 2>&1` with a check that every package is installed, such as `[ $(dpkg-query -W -f='${db:Status-Status}\\n' {packages} 2>/dev/null | grep -cx installed) -eq $(echo {packages} | wc -w) ]`. Unverified: that the farm distribution's dpkg-query knows the db:Status-Status field (dpkg 1.17.11 and later)."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: cmd/lymfarm/main.go:57
    summary: "The production server now keeps a hard core limit below 1, but every production runner calls LimitCoreDumps(false) in a nested user namespace and fails, so the farm fails its namespace probe with a way forward that does not name the limit."
    fix: "In cmd/lymfarm/main.go serveCommand, call `farmserve.LimitCoreDumps(opts.StandIns)` in place of `farmserve.LimitCoreDumps(true)`. A production server under a hard limit below 1 then exits at once with its own cause, as runners would. Reword the comment above the call and the package doc lines that say the server keeps a lower hard limit. Only the test-only mode keeps one."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/ramroot_integration_linux_test.go:269
    summary: "Commit 9768784a8's Loosened-Check trailer for TestServerReusesItsRAMRoot names the added builds and trees entries, not the removed assertion that the third server's log names the refused resize."
    fix: "Add a commit to the range whose message carries the trailer `Loosened-Check: TestServerReusesItsRAMRoot — dropped the assertion that the third server logs a refused resize — mountTmpfs now returns before any remount of a tmpfs already mounted, so no resize is tried and the new assertions check that the mount is kept as it was`. Change no code in that commit."
---

### [BLOCKING] The setup script's RAM-root remount can never run, so moving a root-paired farm leaves an unusable RAM root

**Location:** internal/gatecli/farmssh.go:225

**Issue:** Step 4 first runs `install -d -o {user} -g {user} -m 0700 {install} {ramroot}`, which sets the owner of an existing directory or mounted tmpfs root to the farm user. Only then does it check `find {ramroot} -maxdepth 0 -user {user}`, which therefore always matches, so the `umount`/`mount` branch is dead. On a root-paired farm, the root-mode server mounted its tmpfs at `/srv/lf` in the distribution's own mount namespace with no `uid=` option. The `pkill` leaves that mount in place. The tmpfs keeps `trees` and `builds` (root-owned, 0700) and `gocache` and `prebuilt` (owned by `lymfarm-run`), and `sweep` keeps all four (`internal/farmserve/ramroot.go:95`). `makeStores`' `MkdirAll` succeeds on them, so the farm user's server serves and grants runs, but it cannot open the tree store or write the Go cache until WSL restarts. The migration steps in `docs/gate-farm.md` ask for no restart. This is the migration the board entry asks for, and the one its switch-over runs on septim.

### [MEDIUM] The setup script misses a root farm server not named exactly `lymfarm`

**Location:** internal/gatecli/farmssh.go:225

**Issue:** The start script can exec `lymfarm.previous` (`lymdirs.FarmPreviousServerName`, set as `previous` in `renderStartScript`). That process's comm is `lymfarm.previou`, which `pkill -x lymfarm` does not match. Such a root server keeps the flock on `/var/lib/lymfarm/lymfarm.lock`. The farm user's start then finds the lock held and hands its pairing over the handoff socket, which the `chown -R` has just given to the farm user. The root server keeps serving, which is the state the board entry forbids.

### [MEDIUM] Comments and a doc still say the farm installs the packages it lacks

**Location:** internal/gateslot/doc.go:129

**Issue:** The diff removes the server's installer: `provision` now logs a lacking package and serves without it. These sites still describe the removed behaviour:
- `internal/gateslot/doc.go:129`: "the farm installs any it lacks before it grants a run".
- `internal/farmserve/language.go:158`: "The farm installs them for a caller of the language".
- `docs/languages.md:67`: "the OS packages a farm installs for a caller of the language".
- `internal/farmlisten/state.go:145`: "a package it failed to install" as a down cause.

The diff updated the twin comment in `internal/langtable/langtable.go` but not these.

### [MEDIUM] The run-level test does not show the tree and build stores masked

**Location:** internal/farmserve/namespace_integration_linux_test.go:56

**Issue:** Runs now share the server's uid, so the masks over `trees` and `builds` are all that keeps a run from other hubs' trees and kept builds. `TestRunnerNamespacesAndMounts` asserts `installdir` empty and the capability sets, but nothing about the stores. The `ServerFileMasks_*` subtests in `TestRun` check only the helper's return value, not that `Run` applies it. The new clause in `pattern/PATTERN-gate-farm.md` says the namespace tests hold that every runner masks "the server's install directory and stores". Extending the broad test makes that clause true and makes the per-helper subtests redundant.

### [MEDIUM] The change description calls a config-meaning change two-way

**Location:** _lym/landing/summary.md

**Issue:** The rubric treats a two-way call as a finding when the diff changes what a config setting means. `gate.farm.ssh` was documented as the farm's destination as root, with `ssh://root@...` as its example. It is now the destination as the farm user, and `resolveSSHTarget` refuses every machine-layer value that logs in as root. The diff also drops `installed` from the `ProvisionState` frame that other lym builds' listeners read. And the operator's re-run of the new setup script turns root login off and removes the root key, which a revert of the code does not restore.

### [LOW] No test fails if ProbeMachine stops running the root probe

**Location:** internal/farmserve/probe.go:94

**Issue:** `TestProbeNotRoot` calls the `probeNotRoot` helper with the literal uids 1000 and 0. The guard the board entry asks for is its call inside `ProbeMachine`, and removing that call fails no test.

### [LOW] Setup step 3 treats a package that has only its config files as installed

**Location:** internal/gatecli/farmssh.go:220

**Issue:** `dpkg -s` exits 0 for any package dpkg holds a status entry for, including one in the `deinstall ok config-files` state. The script then skips `apt-get install`, while the farm's `readInstalledPackages` counts the package as lacking and logs it on every provision. Re-running the script never installs it.

### [LOW] A hard core limit below 1 lets the production server start with runners that all fail

**Location:** cmd/lymfarm/main.go:57

**Issue:** `serveCommand` now always passes `true` to `LimitCoreDumps`, so a server under a hard core limit of 0 keeps 0 as both limits. Production runners pass `opts.StandIns`, which is false. In their nested user namespace they may not raise the hard limit to 1, so every runner ends, the namespace start probe's included, and the probe names `wsl --update` as the way forward. Before the diff, a root server raised the limit.

### [LOW] A Loosened-Check trailer does not name the assertion it removed

**Location:** internal/farmserve/ramroot_integration_linux_test.go:269

**Issue:** Commit 9768784a8's second `Loosened-Check:` trailer describes the expected entries gaining `builds` and `trees`, which adds checks. The assertion the diff removed is that the third server's log names "refused its new size", together with the script's `sed 's/^/log /'` capture. No trailer names it. The removal follows from the deleted resize, so a trailer that names it and its cause closes the finding.

## Rejected

- Code-correctness lens, inheritable capabilities left raised (`internal/farmserve/sandbox_linux.go`): the commands process execs `/proc/self/exe`, which has no file capabilities, with the ambient set empty, so its permitted set is empty. Every later exec under no_new_privs is clamped to that empty permitted set, so no file's inheritable capability can come back.
- Code-correctness lens, `startInNamespaces` reporting EPERM in place of the refused user namespace: the server logs the refused namespace as a warning just before the fallback. Before the RAM root is ready that log goes to standard error, which is the start log, so the start log still names the real cause.
- Code-tests lens, narrow `ServerFileMasks_*` subtests: folded into F4, whose fix removes them once the broad test covers the stores.
- Code-affected-set lens, PATTERN-gate-farm clause overstating its test: folded into F4, whose fix makes the clause true.
