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
    disposition: fixed-differently
    reason: "The proposed error wrapped RequireWarpWorktree's own text, which tells the operator to run lym from the paired warp worktree; that advice is wrong for show and contradicts the way forward the proposal appends. The refusal now has its own message and drops the wrapped error. The proposed skip of the task stand-in was not made, since the check passes it."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1, F3, F4, F5, F7 (commit `2a4e0b4c8`, then `5b4b6a287`):
  - `describeSession` builds the Location through `lymcwd.NamedWorktreeThrough` with a reader that always answers `fs.ErrNotExist`, so show reads nothing under the hub.
  - `describeSession` refuses a records sibling and the Bolt checkout through `fabricengine.RequireWarpWorktree`.
  - `docs/area-contract.md`, `docs/overview.md` and `showCmd`'s Long text say the contract is computed by the same code that builds the ruleset, from the area file and machine as they stand, and that a running area keeps its own until restarted.
  - The Sockets bullet names the farm folder, and the home-folder refusal says "cover the whole home folder, being the home folder itself or a folder above it".
- F2 (commit `2d3aaac7f`): `TestArea` plants a symbolic link at `<hub>/linked-weft/.lym-anchor` to a file holding an absolute path, runs `area show --task linked`, and asserts the output does not hold that content.
  - Red-checked at tier2: with `NamedWorktree`'s reading reader restored in `describeSession`, the step failed with `lym [area show --task linked] exited 1: ... recorded anchor ... is unusable: invalid lym anchor subpath "/distinctive-leak-marker"`.
  - With the fix, `TestArea` passed.
  - The break was restored by editing; `git status` showed a clean tree before the commit.
- F6 (commit `b10a75e0d`): `TestContractOf` became the `ContractOf` subtest of `TestRuleset`, over the rules it already computes, and `contract_test.go` is deleted.
  - Red-checked at tier0: with the execute branch of `ContractOf` appending to `Read`, `TestRuleset/ContractOf` failed on the `Execute` list.
  - Restored by editing; `git status` was clean afterwards.
- Gate repair (verify's fabric-vocabulary guard): `show.go` now calls `fabricengine.RequireDrivableWorktree`, and `TestArea` names the records sibling through `fabricengine.RecordsWorktree`, so neither file holds a bare weft/warp token or imports the weft naming package.
  The guard test and `TestArea` pass again.
  That edit left the import block's closing parenthesis on the last import's line; the next commit restores the line break, and `lym loom fmt` reports the file formatted.
- Gates: tier0 over `internal/areaengine` and `internal/areacli` passed, `TestArea` passed at tier2, and the comment lint was clean.

## Self-check

- fix-code-correctness, LOW: the F5 refusal carries two conflicting ways forward. fixed-differently, merged with the fix-proposal finding below: the refusal has its own message.
- fix-consistency, LOW: `docs/overview.md` still said the contract is read from the ruleset the area applies. fixed in commit `5b4b6a287`.
- fix-proposal, LOW: the F5 refusal carries two conflicting ways forward. Same as the first line; fixed in commit `5b4b6a287`.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
