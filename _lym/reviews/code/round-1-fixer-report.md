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
    reason: "Made as proposed, then narrowed after the self-check: a removed slug counts as the board's own only when origin holds the entry unchanged, or not at all, and no origin entry has gained a wait on it. The proposed set stripped a done or running action's wait on an entry whose removal the replay then reported lost or refused."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: disputed
    ground: premise false
    rebuttal: "A board built under --board-path cannot release anything. It is built from a config holding only the path, so it has no README name, and the write critical section refuses every write on such a board before settleActions, and so before checkRelease, runs. Every mutating method goes through that section, and an existing test asserts the refusal."
    evidence:
      - internal/boardcli/cli.go:164
      - internal/boardengine/board.go:184
      - internal/boardengine/board_test.go:26
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

## What changed

- F1: `pattern/PATTERN-leaf-packages.md` names `yamlengine` in the import set of `internal/actionconfig`.
- F2: `settleActions` takes `renamedTo` and refuses a run agent's rename of an action.
- F3: `actionWrite.judge` counts a change between a null and an empty status as a change of the action.
- F4 (fixed differently): `checkActionLocks` and `checkRunLocks` take `ownWait`.
  A replay passes the set `replayedOwnWaits` computes from the commit and origin's board.
  The two existing `CheckRunLocks` tests pass nil.
- F5: the direct write passes an `ownWait` that accepts every slug for a raddle filing.
  The action section of `internal/boardengine/doc.go` names that move, on a direct write.
  It has no test.
- F7: the refusal of an `issues` field on an action names a way forward for a merge. It has no test of its own.
- F8: the `set-deps` help of `lym board` speaks of an entry and names the action's limits.
- F9: the board row of `README.md` names actions.
- F10: the comment on `OwnerEntry.IsTask` no longer lists other kinds.

The last `lym gate test --guards ./internal/boardengine` passed, and the earlier one over `boardengine` and `boardcli` passed too.

Red-checks, each run with the covered code broken and then restored:

- The rows "a run's agent renames none" and "a run's agent withdraws no release with an empty status" of `TestUpsertVerbs` failed with a nil write error.
- The rows `APruneThatStripsADoneActionsWaitLands` and `ARenameOfARunningActionsWaitLands` of `TestFabricReplay` failed with the action's change refused and the removal refused as a dangling dependency.
- The rows `APruneWhoseRemovalIsLostKeepsADoneActionsWait` and `APruneOfAnEntryOriginWaitsOnAnewKeepsADoneActionsWait` failed with the action's refusal missing once every removed slug counted.

## Self-check

- fix-code-correctness, LOW, a replay strips a locked wait though the removal does not land: fixed with my own change (commit `2bd4a0887`).
  A removal refused for another reason, such as a lock on the removed entry, can still leave the strip in place, as it does for other entries.
- fix-proposal, LOW, the same defect: merged with the line above.
- fix-code-consistency, MEDIUM, the `doc.go` sentence on a filing's move reads as holding in a replay: fixed; the sentence now says it holds on a direct write.
- fix-code-correctness, LOW, the same sentence: merged with the line above.
- fix-proposal, LOW, the same sentence: merged with the line above.

The replay still refuses a filing's move of a running action's wait, so a filing replayed after a rejected push lands its parts and leaves that action waiting on the run entry.

## Disputed

- F6, premise false: see the entry's rebuttal and evidence above.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
