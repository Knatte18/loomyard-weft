---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## Changes

- F1: an empty commit carries the `Pattern-Departure: PATTERN-gate-farm` trailer.
- F2: step 1 of the root-paired move in `docs/gate-farm.md` says pair names the script and starts nothing.
- F3: `writeFarmMachineSetup` gives every error a way forward.
- F4: the record holds a public key per hub, validated on read, and the script authorizes every distinct one.
- F5: a refused key has its own farm-start text.
- F6: the probe also prints each package's `Provides`, and a provided name counts as held.
  The review left the `${Provides}` text unverified.
  I read it with `dpkg-query` on this machine (Ubuntu), as `name (= version), name`, not on the farm's release.
- F7: `farm_trusts_key` is null for a farm machine that did not answer.
- F8: a pairing drops each recorded hub whose path no longer exists.
- F9: the way forward names `LOCALAPPDATA` on Windows.
- F10: the change description's claim is corrected; it also describes the changes above.

Tier0 of `internal/gatecli` and `internal/lymdirs` passed, and so did `TestFarmPair` in tier1.

Red checks, each by breaking the code and seeing the named assertion fail:

- `TestWriteFarmMachineSetup`: authorizing the pairing's key alone, skipping the prune, ignoring the key validation and
  dropping the error wrapping each failed their own assertion.
- `TestLackingPackages`: ignoring `Provides` failed `ANameAnInstalledPackageProvidesIsHeld`;
  counting a removed package's `Provides` failed `ANameOnlyARemovedPackageProvidesIsLacking`.
- `TestRenderFarmSetupScript` and `TestWriteFarmMachineSetup`: dropping the package list and `openssh-server` from step 3
  failed the rewritten assertions.

F5 and F7 have no new assertion.

The verify gate then failed `TestGofmt_ModuleFilesAreFormatted` on `internal/gatecli/farmssh.go`, which F4's edit left unformatted.
`lym loom fmt` fixed it in a commit of its own, and tier0 of `internal/testkit` and `internal/gatecli` passed after it.

## Self-check

- fix-code-correctness, LOW, setup script step 3 does not count provided names: fixed.
  Step 3 now counts them and installs only what is lacking.
  I dry-ran its check on this machine with `apt-get` replaced by `echo`; the batch script has not run on Windows.
- fix-proposal, LOW, a replaced key is authorized again until every hub re-pairs: fixed in `docs/gate-farm.md`.
- fix-proposal, LOW, step 3 disagrees with pair: fixed, same as the first line.
- fix-consistency, LOW, `FarmMachineRecordName` comment: fixed.
- fix-consistency, LOW, `docs/overview.md` names one key: fixed.
- fix-consistency, LOW, the script's `rem 5.` line names one key: fixed.
- fix-consistency, LOW, an over-long line in `docs/gate-farm.md`: fixed.
- fix-affected-set, LOW, `docs/overview.md` names one key: fixed.
- fix-affected-set, LOW, step 3 disagrees with pair: fixed.

## Disputed

## Deferred

## Rulings
