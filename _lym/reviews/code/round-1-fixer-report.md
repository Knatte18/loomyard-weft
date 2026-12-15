---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The review proposed counting a record when `len(record.Packages) > 0`. The self-check showed a record whose only hubs were deleted from disk still counts, so `pairedFarmDestination` now counts a record only while `listsExistingHub` finds a listed hub whose path exists. The doc comments, the farmdoc.go lines and the farmcore.JoinFacts wording follow."
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The review proposed taking the join lock before reading the stamp. The self-check showed that puts a lock file write on every gate call. `joinFarmInBackground` now checks the stamp lock-free, and takes the lock only once a pairing is due, then decides again under it."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1, F5, F7 (commit `572602e16`, refined in `817879bd6`):
  - `pairedFarmDestination` in `internal/gatecli/farmmachine.go` counts a record only while it keeps an SSH destination and `listsExistingHub` is true.
  - It collects the path of each record `state.ReadJSON` fails on, and when no destination is found it returns a refusal that names those paths and the way forward.
  - `internal/gatecli/farmdoc.go` states that a record counts only while it lists a paired hub whose path exists, and no longer repeats the toolchain note that `doc.go` holds.
  - `TestWriteFarmMachineSetup` in `internal/gatecli/farm_test.go` now asserts that after every hub left the first farm machine the second one's destination is returned, and the two-machines refusal needs a re-created hub paired with the first one.
  - It also asserts that a record whose only hub's directory is gone does not count, and that an unreadable record is named when it is the only one.
  - Red-checked:
    - `len(record.Packages) > 0` removed from the condition: `TestWriteFarmMachineSetup` failed at the first changed assertion, which got the two-machines refusal.
    - `len(record.Packages) > 0` in place of `listsExistingHub`: it failed at the deleted-hub assertion, which got the two-machines refusal.
    - Both breaks were restored, and `git diff` was empty afterwards.
- F6 (commit `ecff38201`): `internal/gatecli/doc.go` moves the two inserted sentences below the root-steps sentences, so "It does every step there that needs root" follows the setup script sentence again.
- F2 (commit `44c9f2f74`): `docs/gate-farm.md` states the per-machine key, the second hub that needs no operator step, the background join with its log `.lym/farm/join.log`, the key a pairing replaces, and that a moved hub leaves this machine's key on the first farm machine.
- F4 (commit `5c60fb15d`, refined in `817879bd6`): `joinFarmInBackground` in `internal/gatecli/farmssh.go` decides again under a write lock on the new `lymdirs.FarmJoinLockName` (`join.lock`) before it touches the stamp and starts the pairing.
  No test drives it, since the review found none that guards anything critical.
- Wording (commit `817879bd6`): the "records its SSH destination" sentences in `farmssh.go` and `internal/farmcore/listener.go` now say the record keeps its SSH destination and lists a paired hub.

The gate (`lym gate test --guards` over `./internal/gatecli`, `./internal/lymdirs` and `./internal/farmcore`) passed after each round of edits, and `lym loom lint-comments` reported nothing.

## Self-check

- fix-code-correctness, LOW: a record whose only hubs were deleted from disk still counts. Merged with the fix-proposal finding below; fixed differently from the review's proposal.
- fix-code-consistency, LOW: "records its SSH destination" wording left in `farmdoc.go`, `farmssh.go` and `farmcore/listener.go`. Fixed.
- fix-code-consistency, LOW: the refusal text that names unreadable records reads correctly. No change.
- fix-proposal, MEDIUM: the F1 proposal still counts a record after its hub is gone. Fixed with `listsExistingHub`.
- fix-proposal, LOW: the F4 lock runs on every gate call. Fixed by taking it only once a pairing is due.

All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None. F3 is a `decision`-class finding held by the parent, so this report leaves it out.
