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
    reason: "The proposed wait for action runners is in place, and the runner also gives way when an anchor change's move record stands. Without that, a waited-out runner read the pull's anchor stop as a records-only stop, left the code unpulled and ran the script."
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

- F1: `actionengine.Reading` has `AdoptHolds`, `readBoard` sets it, and `StartNext` starts nothing under it.
  Red-checked: without the condition, `TestActionFlow_OverOneHub` failed with "the action started under a standing adopt hold".
- F2: `pull` reads the pause before and after the pull, and the new `pullPrime` carries a gate whose sleep fails at once.
  The unverified point in the finding holds: the gate's error leaves `gitexec` and `HoldRemoteRefs` without a retry.
  From the self-check, `actionengine.ErrPullPaused` also releases the action when the pause lifts before the second read.
  No test covers F2, and it is not red-checked: no test harness drives a pause that stops a network call of the pull.
- F3: `observe` counts a runner that only the second read names as live.
  No test covers it, since nothing can write the claim between the two reads.
- F4: the action step is split into `settleActionStep` and `startActionStep`, each with its own failure episode.
  Red-checked: with an owed catch-up holding the settling, the `AnOwedCatchUp` row failed with "settled 0 times".
  The `AReplacedBinary` row now runs the whole tick too.
- F5: the anchor move waits for action runners through the `ActionRunners` seam, and `readStanding` blocks under a move record.
  Red-checked: without the wait, the `TestChangeAnchor` wait case failed on one missing `wait` call.
  Red-checked: without the block, the `anchor change` case of `TestActionFlow_OverOneHub` failed with "the script ran".
- F6, F7, F8, F9, F10: comment, help and `pattern/` text.
  F7 also covers `internal/battenshed/land.go` and `internal/hibernatecli/doc.go`, which the finding did not list.
- `cmd/lym/testonlycode_linux_test.go` names `internal/actioncli` among the test users of `boardengine.WriteHold`.

The gate with `--guards` passed over the changed packages, and tier 1 passed for `internal/actioncli` and `internal/fabriccli`.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the `LandLock` comment in `internal/battenshed/land.go`: fixed.
  Its unchecked twin in `internal/hibernatecli/doc.go` was stale too, and is fixed.
- fix-proposal, MEDIUM, the `Pull` seam comment claimed more than the code does: fixed, the comment is narrowed.
- fix-proposal, LOW, a pause lifted right after failing a call settled the action as failed: fixed.
- fix-proposal, note that F5's wait matters only for a runner its dobby no longer parents: no change asked.

## Remaining limits

- A pause that arrives while a fetch or a host wait is already in progress does not end it.
  The pull then holds the locks until that call ends, at most 10 minutes.
- Not one of the findings: when origin's records carry an anchor marker the pull would cross, the pull leaves the code unpulled
  and returns it as `recordsStop`, so the runner logs it and runs the script on the older code.
  This follows from reading `internal/battencli/primeeffects.go` and `internal/fabricengine/pull.go`; it was not reproduced.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
