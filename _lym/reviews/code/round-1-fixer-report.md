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
---

## Changes

- F1: new kit `internal/testkit/accountkit` (stdlib only) with `SeedLoggedInAccount(home)`.
  `seedAccountHome` in `internal/battencli/testmain_integration_test.go` and `loggedInAccountEnv` in `internal/loomcli/smoke_helpers_test.go` call it.
  `enforcement_test.go` asks a kit for imports only, so no doc.go or allowlist row was needed.
- F2: the kit declares `AccountDirName` and `CredentialsFileName`.
  `accountpick_integration_test.go` uses them in place of its two literals.
  The self-check found the same literals in `internal/shuttleparity/seats_test.go` and `tools/tokencount/reads_test.go`; both use the constants too.
- F3: `TestMain` calls `lymtemp.Remove()` before `os.Exit(1)` on a seed failure, printing a failed removal.
- F4: the `seedAccountHome` doc names the per-user state directory, through `XDG_STATE_HOME` or on Windows `LOCALAPPDATA`.

Commits: `adcb79739` for F1 to F4 (they share files, so one group), and a second for the two extra F2 sites.
A later gate refused two comment layouts: the F4 doc line over the length limit and the kit's package doc wrapped mid-sentence.
Both comments were rewritten one sentence per line, with no change to their meaning.
Gate: tier0 on the touched packages passed with 0 failures before that repair.
The integration and tmux tiers were not run, so the seeded home is vetted and compiled but not exercised at runtime.
No test was added or changed in its assertions, so no red-check applies.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-consistency: LOW, other literal sites in `seats_test.go` — fixed.
- fix-proposal: reported, no findings.
- fix-affected-set: LOW, `seats_test.go` and `tools/tokencount/reads_test.go` literals — fixed (same change as above).

## Disputed

None.

## Deferred

None.

## Rulings

None.
