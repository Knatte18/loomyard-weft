---
dispositions:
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
---

# Fixer-report, round 1

F1 is a `decision`-class finding held by the parent, so it is left out.

## Changes

- F2: `unregisteredRefusal` names, for a task worktree, pinning another letter with `lym claude account set <letter>`, changing the entry's account with `lym board upsert` or `beam.task_account` in the beam.yaml above, and `set auto` only as the way off a pin.
  Added `taskAccountSettingKeyName`.
  The claudeengine package doc names the same ways forward.
- F3: the account-change notice of a board upsert says the change reaches the running pair at its next launch, a running session keeps its account, and a pin stays until `set auto`.
- F4: `TestEngineWorktree` also calls `Account("B")` per row: a task row expects value `B` and the pin's place, the prime and beam rows expect the `Account("")` result.
  Red-checked: with `chain.Pin = pin` in `worktreeAccount` changed to `chain.Pin = ""`, the `TaskPairReadsThePrimeOverItsOwnFile` subtest and the parent test failed under `lym gate test --tier 1`; the line was restored and `git status` showed `engineworktree.go` unmodified.
- F5: `account show` labels a task's resolved line, and its failure line, `account`, keeping `beam.account` for the prime and a beam.
  The expected lines of `TestClaude_ShowAccounts` follow, and both the group and the `show` help name the account setting and where it is set.
- F6: the hubgeom package doc names `beam.task_account`, `ListedAccounts`, the pin and the orch's account of the prime or a beam.
- F7: the `Absent` field doc, the `AccountBeamAbsentError` and `IsAccountBeamAbsent` docs and the PATTERN-config-layers bullet name both account keys, and the bullet's way forward names the entry's `account` for `beam.account` only.
- F8: the `PrepareRunSettings` doc and runprofile's package doc name the `beam.task_account` refusal.

After the gate flagged wrapped and over-long comment lines, the comments of F2 and F6 were rewritten one sentence per line:
`accountrow.go`'s `unregisteredRefusal` doc, the claudeengine package doc and the hubgeom package doc.
No wording changed beyond the line breaks.

## Self-check

- fix-code-correctness, LOW: the `account show` failure line still said `beam.account` for a task: fixed.
- fix-consistency, LOW: the `show` command's help still said `beam.account it follows`: fixed.
- fix-proposal, LOW: the PATTERN bullet's way forward named the entry's `account` for `beam.task_account`: fixed.
- fix-proposal, LOW: the `AccountBeamAbsentError` doc named `beam.account` alone: fixed.
- fix-proposal, LOW: the `show` failure line: merged with the first entry, fixed.
- fix-affected-set, LOW: the `show` help: merged with the second entry, fixed.
- fix-affected-set, LOW: the `AccountBeamAbsentError` and `IsAccountBeamAbsent` docs: merged with the fourth entry, fixed.
- fix-affected-set, LOW: the claudeengine package doc named only `lym claude account set` for a task: fixed.
- fix-affected-set, LOW: PATTERN-config-layers line 135 leaves out `beam.task_account`: disputed, premise false.
  The line is about the task's entry values, and an entry never sets `beam.task_account`, since its `run_settings` refuse the key and name the prime's or a beam's beam.yaml.

## Disputed

- Self-check finding on PATTERN-config-layers line 135, ground `premise false`:
  the line lists what a task's entry sets, and `configreg.PrepareRunSettings` refuses `beam.task_account` there (`internal/configreg/runsettings.go:43`).

## Deferred

Nothing deferred.

## Rulings

No parent ruling reached this round.
