## Fixed

- `TestDecodePairing/FieldNames` (`lymnet/farmwire`): commit 97550e23a added `RunResult.CacheFault`, and the pinned field-name list did not hold it.
  Added `cache_fault,omitempty` to that row in `pairing_test.go`, committed as a `fix:` commit.
  The test passes in `lym gate test --tier tier1 ./lymnet/farmwire`.

## Left: the gate still fails

`lym gate test --gate darn-write` exits 1 on a finding the report does not list, which my one-line edit did not cause:

- Test-count budget, tier1: `github.com/Knatte18/lymnet/farmserve` declares 246 tests, past the 244 at the merge base.
  Clearing it takes folding tests into fewer, broader ones, or `lym gate baseline raise <package> --reason <why>`.
  That is a choice for the card's owner, so I made neither.

The same run reports no other failure. It also notes two gaps in what it covered:

- It did not run `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` (`internal/gatecli`), which the change adds or edits.
- The farm skipped 14 tests for a missing program or host capability, and 13 of them did not run on this machine either.
