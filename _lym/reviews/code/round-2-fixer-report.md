---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Ran the test instead of listing it as not run: this round's passing `lym gate test --guards ./internal/battencli ./cmd/lym` call and a passing tier0 call selecting TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet both ran it, so the proposed bullet would be false. The stale bullet saying TestPassNetworkGate was not run is removed, since it passed at tier1."
  - id: F2
    disposition: fixed
---

## Changes

- F2, commit `80aaa8e4c`:
  - `internal/battencli/arm.go`: `armAt` gates the network calls ahead of the start only for an in-process pass.
  - `internal/battencli/wire.go`: `wire` calls `gateNetworkCalls` again.
  - `internal/battencli/arm.go` and `wire.go`: folded an `if` pair and some comment lines to stay within the file-length ratchet.
  - `cmd/lym/filelength_test.go`: the `arm.go` entry is lowered to 1106; `wire.go` stays at 1689.
  - `internal/battencli/wire_seams_test.go`: restored `TestWire_PointsTheNetworkGateAtItsSlug`, which drives `wire` again.
- F1 and F2, change description (`_lym/landing/summary.md`): the battencli bullet and the Design decisions bullet now say where each kind of pass moves its gate, and the not-run bullet is gone. `lym loom validate-description` passes.

### Red checks

- `TestWire_PointsTheNetworkGateAtItsSlug` (tier0), with `wire`'s gate call removed: failed with "a network call after wire did not wait".
- `TestPassNetworkGate` (tier1), with `armAt`'s gate call removed: the row `A_cancelled_passs_start_claim_stops_at_the_gate` failed with "the call = <nil>; want an error wrapping context.Canceled".

Both breaks were restored, and `git status` was clean afterwards.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

No ruling message reached this fixer. The arbiter's ruling quoted in the review's F2 is applied as that finding's fix.
