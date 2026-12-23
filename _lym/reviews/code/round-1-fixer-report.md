---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The warning does not assert that nothing was installed because the head moved: a lym still behind after the deploy can also come from a commit landing after the install. It says the installed lym still predates the head, as when the head moved during the deploy."
  - id: F5
    disposition: fixed-differently
    reason: "The new function takes the stamped revision, not the binary's path, so its rows need no binary stamped with an arbitrary commit; writeRelease keeps reading the installed file's stamp, since deploys share the deploy lock and another may replace the file."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F1:** `installAndSign` creates the Go bin directory before the plugin sync.
  The fixture makes no bin directory, and the green step of the flow test runs with no `lym` installed.
  Red-checked: without the `os.MkdirAll`, `TestSignedDeploy_InstallsAndSignsOnlyAfterAGreenReleaseGate` failed at the green step.
- **F2:** the clause about a broken installed `lym` is printed only when that `lym` ran the gate, and says to move it aside.
  The change description says the same.
- **F3:** a gate run by the newly built `lym` passes `--host local`.
  The unverified keep-off case: `farmcore.RunBar` answers `BarHostLocal` (`lymnet/farmcore/placement.go:111`),
  and `placeRun` returns on a bar before it places the run (`internal/gatecli/farmroute.go:145`), so the run stays on this machine.
  Red-checked: with `false` passed for `hostLocal`, the flow test failed at its first step.
- **F4, fixed differently:** `deployStale` reads the state again after a deploy and warns when the build is still behind or the state does not read.
  Red-checked: with the warning disabled, `TestAdopt/ADeployThatInstallsNothingIsAWarningNamingTheHandDeploy` failed.
- **F5, fixed differently:** `checkStamp` runs on the built `lym` before the install, and again on the installed file before the signing.
  `TestCheckStamp_RefusesALymNotStampedWithTheCommit` holds the moved rows.
  Red-checked: with the check returning nil, both refusal rows failed.
  No test fails if `run` or `writeRelease` stops calling it.
- **F6:** each error between the green gate and the signing says what changed, the one from `reportInstall` included.
- **F7:** the listed texts say the gate runs before anything is installed.
- **F8:** `failPlacement`, `netstate` and the sibling comments say the lock is held while a deploy installs and signs.
- **F9:** `farmdoc.go` and the cause `placeTier` prints name the installed `lym`'s missing release and the newer one the pass allows.

## Self-check

- fix-code-correctness, LOW, the installed file is no longer stamp-checked before signing: fixed differently.
  The check is restored in `writeRelease`; hashing the built file was not done, since it would sign a higher serial for a `lym` that is no longer installed, over the other deploy's release.
- fix-code-correctness, LOW, `--host local` still let an unpaired hub pair and start a listener: fixed.
  `lym gate test` skips the join in a call of host local (`internal/gatecli/run.go`). No test covers it.
- fix-proposal, LOW, F5 removal of the stamp check: fixed, the same change as above.
- fix-proposal, LOW, F3 join path: fixed, the same change as above.
- fix-code-consistency, LOW, `docs/overview.md` still called it the running-deploy lock: fixed.
- fix-code-consistency, LOW, old wording in `internal/gatecli/farm_test.go`: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
