---
dispositions:
  - id: F1
    disposition: fixed
---

# Code-Review round 2 — fixer report

## What changed

F1, commits `c6872fa92` and `de0e16642`:

- `keepRoots` now looks through `lookAtRoots`, which removes every peer's files on disk while the policy covers no peer and no run is on disk, a clean-up due or not.
- The status record has `holds_disk`, the server writes the record anew after a look changes it, and `decideServerStep` leaves a server with no farm role that holds disk files.
- `keepAndStart` disables the own-user farm server's unit with no stop; in any other mode it still stops it.
- `lym peer leave` notes on a machine that had a farm role that files may stay, and names the step to take before a leave.
- The `start` help, the join's question, the package docs, `docs/gate-farm.md` and `docs/overview.md` say the same.

One row was added to the table of `serverkeeper_test.go`.
The review asked for two, and the existing row `WithNoFarmRoleAnIdleServerIsStopped` already covers the server that holds no files.

Red-checked at `tier0`, all three breaks in the tree and then restored:

- `decideServerStep` without `!facts.holdsDisk`: `WithNoFarmRoleAServerThatHoldsFilesOnDiskIsLeft` failed with step 1, want 0.
- `lookAtRoots` without `coversNoPeer`: `ALookRightAfterACleanUpUnderAPolicyThatCoversNoPeer` failed, with both peers' files kept.
- `keepAndStart` with the stop back: the `TestPeerVerbs` subtest of the join that drops the farm role failed on `disable --now`.
  This settles the fact the review left unverified.

`lym gate test --guards ./lymnet/farmserve ./internal/peercli` passed for the first commit,
and `lym gate test --guards ./lymnet/farmserve` passed for the second.

## Self-check

- fix-code-correctness, LOW, a farm server unit that is active but never serves is no longer stopped when the role drops: disputed (every fix worse).
- fix-code-consistency, LOW, `docs/overview.md` still said the server stops once the role goes: fixed.
- fix-code-consistency, LOW, the status record section of `lymnet/farmserve/doc.go` did not name the disk field: fixed.
- fix-code-consistency, LOW, `docs/gate-farm.md` promised removal also where the server is down: fixed.
- fix-proposal, LOW, the same sentence of `docs/gate-farm.md`: fixed, merged with the line above.

## Disputed

- Self-check, fix-code-correctness, ground `every fix worse`.
  The premise holds for a hung or crash-looping unit.
  A stop for a unit that does not serve yet would also end a server still in its start,
  which prunes revoked peers' files before it writes its pid file (`lymnet/farmserve/serve.go:270-275`),
  so the stop would strand the files the arbiter ruled are to be removed.
  The ruling also names a disable with no stop, which `block` and `forget` already use (`internal/peercli/block.go:232`).

## Deferred

## Handed to the parent

## Rulings
