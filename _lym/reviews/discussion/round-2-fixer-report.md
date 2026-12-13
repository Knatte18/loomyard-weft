---
dispositions:
  - id: F16
    disposition: fixed
---

## Changes

- F16 (fixed as proposed): the premise holds, because `TestNoDestructiveBypass_FabricengineProductionSource` returns on `allow.Allowed(f.Rel)` before its banned-token loop (`cmd/lym/destructiveguard_test.go:217-219`), and every `destructiveGuardAllowlist` row is a whole-file `scankit.Entry` row (`:87-118`).
  In `_lym/discussion/decision-record.md`:
  - D4: after the token-scoped exemption, added that the new delete token is checked in every scanned file, the whole-file allowlisted ones included, ahead of the allowlist's early return, so housekeeping's token row is the token's only exemption. Also added that today the early return skips every banned token for each whole-file row, `destroy.go` and `boltsquash.go` among them.
  - D4 Rationale bound: left unchanged, since it now holds.
  - D4 guard criterion: it now also fails on the new delete token in a whole-file allowlisted file such as `internal/fabricengine/boltsquash.go`.
  - PATTERN-fabric-boundary Review bullet: added that the file the token-scoped exemption names is the only one in the package that may hold the new delete token, the whole-file allowlisted files included.
- Self-check (fix-way-forward, LOW): D4 now says the guard's failure on the new token names a token-scoped row as the exemption to add, never a whole-file row.

No test was added or changed, so nothing needed a red-check.

## Self-check

- fix-consistency: no findings.
- fix-claims: no findings.
- fix-proposal: no findings.
- fix-way-forward, LOW: the guard's failure message points to a whole-file allowlist row, which no longer clears the new token. Fixed as proposed, with one sentence added to D4.

No fork created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Rulings

None.
