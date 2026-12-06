---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

F4 is a `decision`-class finding held by the parent, so this report leaves it out.

## Changes

- **F1** (`accountrow.go`): `writeSettledRow` now calls `letters.hubCandidates(accounts)` and `c.refreshStaleReadings(candidates)` before `updateAccountFile`.
  Its doc comment says so.
  The self-check fork's finding that the claim holds only while a try is recorded led to rewording it:
  a request runs under the lock only when a try could not be recorded.
  Commits 7d63d922d and 1c2745ef4.
- **F2** (`_lym/landing/summary.md`): `**Door:** one-way`.
  `lym loom validate-description` answered ok.
  The summary's lock sentence now also names `writeSettledRow` and the extra refresh a fixed-letter row makes.
  The `_lym` path is not committed, as the round's rules say.
- **F3** (`docs/reference/claude-accounts.md`): a bullet on the self-taken reading, with its token, expiry, darwin, failure and once-per-span rules.
  It sits after the ledger bullets, in the reference's own words.
  Commits eb6d75a99 and dcf914bca.
- **F5** (`selfreading.go`, `selfreading_test.go`): `parseUsageAnswer` passes `reading.ResetsAt.Round(time.Second).Unix()` to `readWindow`, and its doc comment says so.
  `liveSevenDayReset` is `int64(1796821200)` with its comment updated.
  Red-check: with the rounding removed, `TestParseUsageAnswer_RecordedAnswers/five-hour-not-started` failed through `lym gate test` (tier0), reading `ResetsAt:1796821199`.
  The line was restored and `git diff` was empty.
  Commit 0c983a7f5, with a comment fix in 1c2745ef4.
- **F6** (`accountverbs.go`): the two doc comments are reworded as proposed.
  The same stale phrase on the window constants in `forecast.go` is reworded too.
  Commits 9c27e4bdd and 1c2745ef4.
- **F7** (`selfreading.go`): `accountAccessToken`'s doc comment gains `A login that records no expiry gives its token unchecked.`
  Commit 0c983a7f5.

The tier0 gate over `./internal/shuttleengine/claudeengine` passed before the self-check:
1175 discovered, 1164 passed, none failed.
`lym loom lint-comments` and `go vet` on the package were clean after the last edits.

## Disputed

None.

## Deferred

None.

## Rulings

None.

## Self-check

Every fork returned a report; each is saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-consistency, LOW: the summary names only the ledger lock as moved out of the request's way. Fixed, summary updated.
- fix-code-correctness, LOW: the refresh also runs for a row settled from a fixed letter. Fixed differently: the review's own cost note accepts it,
  and a skip needs the setting resolved before the lock, which `settleRow` documents as called only inside the resolution. Instead the summary now states the cost.
- fix-code-correctness, LOW: "so no request runs under it" overclaims when a try cannot be recorded. Fixed, comment reworded.
- fix-code-correctness, LOW: test comment says fractions are dropped, though the reader now rounds. Fixed.
- fix-proposal, LOW: the same fixed-letter cost as above. Same disposition, same reason.
- fix-proposal, LOW: the docs bullet's placement and wording. Fixed, moved after the ledger bullets and reworded without "account judgment".
- fix-affected-set: no finding; it noted the same stale phrase on `forecast.go`'s window constants, fixed under F6.
