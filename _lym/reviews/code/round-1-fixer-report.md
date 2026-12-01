---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed trailing exec tail -f cannot work in TestFarmRunStalledClientIsCancelled, where the command blocks in head and never reaches the exec, so that command became ln -s /dev/zero to a path beside the pid file and exec head on that path, putting the marker in head's own argv. The other two tests took the proposal as written."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The proposed row lowers user.max_user_namespaces in a user namespace the test makes, but the farm server runs mapped to the test's own uid, which may not write that sysctl. The row starts the server as uid 0 of its user namespace through a new lymbin.StartFarmAsNamespaceRoot, which writes the limit before it execs the server."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The proposed grep for zombies after a fixed sleep 1 passes whenever the orphan has not yet exited, and the sleep is a fixed real-time wait. The row records the orphan's pid and polls until its /proc entry, which a zombie keeps, is gone or a deadline passes."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed-differently
    reason: "The proposed call of own with the test's own uid and gid passes by construction, since a chown to the same owner changes nothing even where a symlink is followed. The test hands the run directory to a supplementary group of the test user, so a followed link shows as a changed group on the outside file. It skips for a user with no such group."
  - id: F15
    disposition: fixed-differently
    reason: "FarmGoDirName has no reader anywhere and its doc claims the directory FarmGoDir holds, so it was deleted; the proposal's other branch, rewording its doc, would leave an unused constant."
---

F4 is a `decision`-class finding that the parent holds, so it is left out.

## What changed

- F1: `farmkit.ProcessesWhere` holds the `/proc/*/cmdline` scan, and `ProcessesNaming` calls it.
  `processesWhere` and its export alias are gone; the farmserve tests call `farmkit.ProcessesWhere`.
- F2: `reapUntil`'s doc says the loop is the commands process's only wait.
  The commit carries a `Pattern-Departure: PATTERN-child-processes` trailer with the reason.
- F3: the three process-end checks now look at a process whose own argv holds the pid file's path.
  The commit also carries a `Loosened-Check:` line for the earlier loosening.
  Not red-checked: no sound way to break the runner's namespace end for one test without hanging the run.
- F5: `prepareInstallDirs` takes the runner binary and chmods it to 0o755, warning on failure.
- F6: `ownSharedDirs` walks each shared directory through the new `ownTree`, which `runDir.own` also uses.
- F7: `TestReadOnlyRemounts` in `namespace_linux_test.go`, one row per skip rule, an injected memory path and `\040`.
  Red-checked by removing `covered` from the walk: the `ACoveringMountHidesAnEarlierOne` row failed.
  The mask, `/proc`, already-read-only, memory-type, injected-path and `\040` rows were not run broken.
- F8: `startRunner` retries only when `refusesUserNamespace` holds, which is `EPERM`, `ENOSPC` or `EINVAL`.
- F9: the `ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers` row of `TestRunSession`.
  Red-checked with the retry disabled: the run gave no result and the row failed.
- F10: `Run` calls `prepareInstallDirs` before `prepareRAMRoot` when `NonRoot` is false.
  A run-user failure and a shared-directory failure each warn on their own.
  The serve tests' `options` set `NonRoot`, so they prepare nothing of the host.
- F11: `nosymfollow` joins the kept flags of `remountFlags`.
- F12: `TheInitReapsAnOrphanOfTheCommand` in `TestRunnerMode`.
  Red-checked with `reapUntil` waiting on the commands pid alone: the output was `orphan=left` and the test failed.
- F13: `TestRunnerNamespacesAndMounts` prints the options of the last `/` entry and asserts the first is `ro`.
  Red-checked with the root's remount removed: the options read `rw,relatime` and the test failed.
- F14: `TestRunDirOwnNeverFollowsASymlink` and `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary` in `rootprep_linux_test.go`.
  Red-checked with `Lchown` made `Chown`: the link's group and the outside file's group both failed.
  Red-checked with the binary's mode changed to 0o600: the mode assertion failed.
- F15: `FarmGoDirName` deleted.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: reported, no findings.
- fix-affected-set: reported, no findings.
- fix-proposal, MEDIUM, F3's `exec tail -f` never reached in the stalled-client test: fixed differently, as F3 above.
- fix-proposal, LOW, F8's errno list omits `EACCES`: disputed, every fix worse.
- fix-proposal, LOW, F6's walk costs startup time with a large cache: disputed, every fix worse.
- fix-proposal, LOW, F10 runs host preparation in the serve tests: fixed, the tests' `options` set `NonRoot`.
- fix-proposal, LOW, F14's test skips for a user with no supplementary group: disputed, every fix worse.

## Disputed

- fix-proposal finding on F8, `EACCES`: ground `every fix worse`.
  An `EACCES` from the start is also what a runner binary without its execute bit answers, which F8 exists to return and not retry.
  Evidence: `internal/farmserve/runsession.go:176`, the `exec.Command` of `s.launch.binary` whose start error F8 passes on.
- fix-proposal finding on F6, startup cost: ground `every fix worse`.
  `sweep` keeps the shared directories' contents, so only a walk over them reaches the root-owned entries F6 describes; dropping the walk restores F6's defect.
  Evidence: `internal/farmserve/ramroot.go:53`.
- fix-proposal finding on F14, the skip: ground `every fix worse`.
  A chown to the user's own group passes with a followed link too, so no test without a second group can tell the two apart.
  Evidence: `internal/farmserve/rootprep_linux_test.go:62`, the group assertions.

## Deferred

Nothing deferred.

## Rulings

No ruling reached me.

## Gate repair

The gate refused the round before it ran any test, for comment lines that wrapped mid-sentence or reached 120 characters.
The doc comment of `Run` in `serve.go` now breaks at sentence boundaries, one sentence per line.
The first sentence of `refusesUserNamespace`'s doc in `runsession.go` is one line under 120 characters, since a split mid-sentence counted as a wrapped break.
Commits hold the repair; no code changed.

## Gate

`lym gate test` over `internal/farmserve`, `internal/farmlisten`, `internal/gatecli`, `internal/testkit/farmkit`, `internal/testkit/lymbin` and `internal/lymdirs` passed.
One call that ran `internal/gatecli` beside the other packages had its test binary killed by the memory guard at 4488 MB, on tests this round did not touch; `internal/gatecli` alone then passed.
