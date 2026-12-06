---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed expiresAt check failed on an absent key; the reader accepts a login that records no expiry (selfreading.go:131), so the check fails only on a present expiresAt that is not an integer. Everything else is as proposed."
  - id: F2
    disposition: fixed
---

## Changes

- **F1** (commits 3a4d6ac14, 1d7d99abf, `selfreading_contract_test.go`, `selfreading_test.go`):
  `TestUsageEndpoint_Contract` now reads each registered account's credentials file before the token search.
  It skips a missing file, fails fatally on another read error, and counts the files read.
  It reports with `t.Errorf`, naming the account number and the field and never a value, a file that does not decode as an object,
  a `claudeAiOauth.accessToken` that is not a non-empty string, and a present `claudeAiOauth.expiresAt` that is not an integer.
  It skips only when no file was read.
  The existing token search and its expired-token skip are unchanged.
  `loginWithToken`'s doc comment gains the sentence tying its file to the shape the contract test checks.
  The file header and the test's doc comment name the new check and skip.
  Fixed differently: the proposed `expiresAt` check also failed on an absent key, which the reader accepts, so it now fails only on a present non-integer.
- **F2** (`_lym/landing/summary.md`, not committed since it is a run record):
  the Recordings bullet's two stale lines are replaced with the proposed text.
  `lym loom validate-description` passes.
- Not red-checked: the changed test takes tier3 and needs a real login, which a gate run does not provide.
  A trace of each drift case (renamed or missing field, string `expiresAt`, non-object file) ends in `t.Errorf`.
  The tier0 run of the package passes (1163 passed, 0 failed, 11 skipped), and `go vet` and `lym loom lint-comments` are clean.

## Self-check

- fix-code-correctness, LOW: absent `expiresAt` reported as a failure — fixed differently, as under F1.
- fix-consistency, MEDIUM: same `expiresAt` disagreement with the reader — fixed differently, as under F1.
- fix-consistency, LOW: file header and test doc did not name the new check — fixed, in 1d7d99abf.
- fix-proposal, MEDIUM: same `expiresAt` finding, merged with the two above — fixed differently, as under F1.
- fix-proposal, LOW: a missing `claudeAiOauth` key shows as an `accessToken` failure, not its own message — fixed as is: drift is still caught, and a separate message is a further improvement the review did not ask for.
- fix-proposal, LOW: the shape loop runs before the skip, so a drifted file fails the test — intended, no change.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
