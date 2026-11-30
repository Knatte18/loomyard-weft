---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The strip is made on the caching branch of TierEnv as proposed, with two differences. It drops every opening -count=1, not the first field alone, because a holder nested in another holder's child leaves one each. It is skipped when the tier's own env sets GOFLAGS, so a hub's explicit -count=1 there still turns its cache off; the proposed strip would have dropped it."
---

## What changed

F1, commits `c219c3308` and `a032c4e4c`:

- `internal/gateslot/pool.go`: `TierEnv` drops the `-count=1` flags that open an inherited GOFLAGS on a caching tier, when the tier's `Env` sets no GOFLAGS.
  The non-caching branch and `WithTestCacheOff` are unchanged.
- `internal/gatecli/doc.go` and `internal/gateslot/doc.go`: say which `-count` is dropped and which still wins.
- `internal/gateslot/pool_test.go`: three `TierEnv` rows in `TestLeaseEnv`.
- `_lym/landing/summary.md`: describes the drop and the new rows; `lym loom validate-description` passes.

The reviewer's unverified point is confirmed: without the strip the new row got `-skip=^tier0$ -count=1 -count=1 -p=4 -trimpath`.

Red-checks, each through `lym gate test --tier 0 ./internal/gateslot`:

- The row that drops the inherited flags failed with the strip removed.
- The row that keeps the tier env's own flag failed with the strip made unconditional.
- The row that keeps `-count=10` failed with the match loosened to a prefix match.

Final run: `lym gate test --tier 0 --tier 1 ./internal/gateslot ./internal/gatecli` passed.
An earlier tier1 run, made while a red-check break was still partly in the tree, also failed `TestStartScriptInstallsAndStartsTheServer` on `bind: address already in use`; it passed in the final run.

One limit remains: a `-count=1` that a session exports itself, for a tier whose env sets no GOFLAGS, is dropped like a holder's, since the two look the same.
`-- -count=1` and `--no-carry` still run the tests live.

## Self-check

- fix-code-correctness: no findings.
  Its note that the `-count=10` row had not been seen failing is covered by the red-check above.
- fix-consistency, LOW (the change description omits the drop): fixed as proposed.
- fix-proposal, LOW (the strip also drops a `-count=1` no holder added): fixed with my own change, in `a032c4e4c`.
  The tier env's own flag is now kept; the session-exported case is the limit above.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
