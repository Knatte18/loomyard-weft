---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed slot lock before the rename is in. The proposed skip of the record update left a hub the earlier record did not list without its throttle, so the hub is now recorded in the earlier directory. A waiter whose directory moved between two lock tries still failed, so the wait now ends with no slot when the directory is gone."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Code review round 1: fixer report

## Changes

- F1 (`dbed9233f`): the help of the post command in `internal/creelcli/cli.go` names `laptop::ly:orch`.
- F3 (`161c36dc0`): the `gate_host` text in `internal/dobbyengine/template.yaml`, the comment of `GateHostFarm`
  and the package doc of `peercli` speak of linked and live peers.
- F4 (`77370cee5`): for a file that also holds a kept retired key, `warnUnknownKeys` names one `--unset` command
  for the other keys instead of the reconcile. `unsetWayForward` builds that command and the kept key's.
  `pattern/PATTERN-config-layers.md` says the operator's own reconcile still prunes a kept key.
  Red-checked: with the new way forward removed, `TestLoadConfig_DropsIgnoredEntriesWithAWarning` failed
  in its retired farm keys subtest.
- F5 (`74d87e04a`): `connectedRow` matches by machine name alone.
  The tier1 run of `hubview` and `viewcli` passed, so no fixture needed a new host name.
  I added no test.
- F6 (`df19472c2`, `02896ff2b`), fixed differently:
  `adoptFarmMachineDir` moves a directory only while it holds its throttle slot,
  and returns a directory it left in place, which `recordFarmMachines` then writes the hub into.
  `holdThrottleSlot` returns no slot and no error once its directory is gone.
  Red-checked: without the write into the earlier directory, `TestRecordFarmMachines` failed;
  without the missing-directory case, `TestHoldThrottleSlot_GivesThisMachineOneRunAtATime` failed.
  What remains: a run whose wait ends on a moved directory reaches the farm machine without this machine's slot,
  so for that one lease two of this machine's runs can be there at once.
  It takes a throttle in force, a waiting run and another gate call moving the directory between two lock tries.
- F7 (`a22a1d1bc`): the throttle section of `docs/gate-farm.md` says an own-user farm machine takes no throttle.
- F8 (`05186592d`, `ee4117186`): `FlagFarmEnabledEveryFarm` flags a value that is no bool and quotes it,
  and the file header of `reinterpret.go` says so.
  Red-checked: with the non-bool case returning nothing, `TestFlagFarmKeys/AnEnvironmentMarkerIsFlagged` failed.

## Self-check

- fix-code-correctness, LOW, a waiting run can still fail on a moved directory (F6): fixed with my own change.
- fix-code-correctness, LOW, an unlisted hub runs unthrottled while the move waits (F6): fixed with my own change.
- fix-code-consistency, LOW, the file header of `reinterpret.go` describes the old F8 behaviour: fixed as proposed.
- fix-proposal, LOW, the waiting run failure: a duplicate of the first fix-code-correctness finding.
- fix-proposal, LOW, the unlisted hub: a duplicate of the second fix-code-correctness finding.

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
