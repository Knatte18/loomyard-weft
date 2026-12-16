---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made the reachable part: tearDownLeftover keeps the pairteardown.Result and logs its Warning at Warn. Left undone: clearing a halted batten record. removeCancelledRunRecord (internal/pairteardown/followup.go:57-65) deletes a record only in state cancelled, and no in-process route clears a halted one; building one is outside this round's write surface and goes to the run's parent as a gap to accept or build."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed RefuseWhenBusy alone does not close the race: the request's Verdict EntryEnded makes driverChecksSkipped true (internal/pairteardown/skip.go:34), so waitQuiet never runs, and endOwned ends the resumed driver before RefuseWhenBusy is read (internal/pairteardown/teardown.go:382-390). For a halted review the fix also leaves Verdict empty, since its entry is not ended, so waitQuiet refuses a busy driver."
  - id: F4
    disposition: fixed
---

## Changes

- F1, `internal/beamcli/dobbydeps.go` `tearDownLeftover`: keeps the `teardown.Run` result and logs a non-empty `Warning` at Warn with the slug.
  The clearing of a halted batten record is not built, see Deferred.
- F2, `pattern/PATTERN-pair-remote.md`: the dobby's leftover bullet now lists the halted review run's pair, removed locally once neither its branch nor its pull request stands.
- F3, `internal/beamcli/dobbydeps.go` `tearDownLeftover`: for `LeftoverHaltedReview` the request sets `RefuseWhenBusy` and drops the `EntryEnded` verdict, so `waitQuiet` refuses a busy driver and the leftover loop retries at its backoff.
  The `cmd/lym/filelength_test.go` ratchet entry for `dobbydeps.go` follows the file's length.
- F4, `internal/pairteardown/teardown.go` (`Request.Landed`), `removal.go` (`removalOf`), `doc.go` (Board claim), plus the twin wording the consistency fork found in `claim.go` and `pattern/PATTERN-pair-remote.md` (settle rule): each now says Landed marks the entry done for landed work or for a review pair whose subject is gone.
- No test was added or changed beyond the ratchet number, so no red-check applies.
- Gate: `lym gate test --guards ./internal/beamcli ./internal/pairteardown ./cmd/lym` passed (tier0, vet, guard tier0 and tier1) after the last code change; `lym loom lint-comments` reports ok.

## Self-check

- fix-code-correctness, MEDIUM: `RefuseWhenBusy` is a no-op under `Verdict: EntryEnded` — fixed-differently into F3's own change above.
- fix-code-correctness, LOW: a halted batten record still outlives its pair, and the Warning repeats on retry — Warning is logged only after a successful removal, so it fires once per removal; clearing is deferred (below).
- fix-code-consistency, LOW: `internal/pairteardown/claim.go:1-2` kept the landed-only wording — fixed.
- fix-code-consistency, LOW: `pattern/PATTERN-pair-remote.md` settle rule kept the landed-only wording — fixed.
- fix-code-consistency: F1 and F3 caller sets left unchecked by the fork; `tearDownLeftover` is the only builder of a leftover pair's `Request`.
- fix-proposal: no findings.
- Every fork returned a report.

## Disputed

None.

## Deferred

- F1, clearing a halted review's batten record after the pair's removal: the reachable in-process route does not exist, since only a cancelled record is deletable (`internal/pairteardown/followup.go:62`).
  Closing it needs the run's parent to accept the gap, or to have a route built outside this round's surface that clears a halted record.

## Rulings

None.
