---
dispositions:
  - id: F13
    disposition: fixed
---

## Changes

- F13, commit `d4344a09a`: option (b) as proposed, no code change.
  The Windows limit and its way forward (copy the file by hand, register again) are added to the `RegisterAccount` doc comment in `internal/shuttleengine/claudeengine/accountregistry.go`,
  the `Long` text of `accountRegisterCmd` in `internal/claudecli/machine.go`,
  and the register bullet of `docs/reference/claude-accounts.md`.
- Self-check finding, commit `2fa4c2a7d`: the same limit is added to the package doc paragraph on `RegisterAccount` in `internal/shuttleengine/claudeengine/doc.go`.
- Both packages build.
  No test was added or changed, so nothing was red-checked.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, the package doc in `claudeengine/doc.go` described the linking and omitted the Windows limit; fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
