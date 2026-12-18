---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The review's fix takes the base name of reservation.Hub as the hub. That field holds the hub's account directory, <hub>/_bolt/.lym/claude, whose base name is always claude (accountreserve.go:122, fabriclayout/hubpaths.go ClaudeAccountsDir). The fix names a reservation's hub from three levels above that directory instead, and a running launch's hub from the base name of its Hub, which is the hub path."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (commits 7818d7196 and 7ae0d64fd): the fallback cap's refusal names each counted session by its kind and place, running and reserved apart.
  - `accountForecast` holds `activePlaces` and `reservedPlaces`, built in `forecastAccount` from the same ledger reads as `activeLaunches` and `openReservations`.
  - A running launch reads `kind in <hub>`.
  - A reservation reads `kind in <hub>/<worktree>`.
  - A launch outside any hub reads by kind alone.
  - `ledgerEntry.activeOn` and `reservation.openOn` hold the filters those reads share.
  - `activeLaunch` is unchanged.
  - Updated: the two expected texts in `forecast_test.go`, `docs/reference/claude-accounts.md`, `doc.go` and the `fallback_cap` comment in `template.yaml`.
- F3 (commit 7818d7196): the refusal joins its groups with ` and `, such as `running build in models and reserved none`.
- F2 (commit 7d5e2f29e): `resolvePacing` refuses `fallback_from` unless `>= 0 && <= 100`, so NaN is refused.
- Red-checks:
  - `TestLoadConfig` row "a fallback threshold of NaN is refused naming the key" fails with the old range check restored: the load returns nil.
  - `TestAccountForecast_Refusal` rows `ARiseOfZeroUnderTheMinimumRefusesAThirdSessionNamingTheSessionsCounted` and `AnAccountWithNoReadingAndNoRateRefusesAThirdSessionCountingItsReservation` fail with the refusal's kind counts restored: the text read `running build 2 and reserved none`.
  - Both breaks were restored, and `git diff` was empty afterwards.
  - The hub-naming correction of the self-check was not red-checked: the fixture still exercises the reservation path, and a wrong base name would read `claude` where the row wants `models`.

## Self-check

- fix-proposal, MEDIUM: a reservation's `Hub` is the account directory, so its base name is always `claude` — fixed differently, as F1 above.
- fix-code-correctness, LOW: the running and reserved places could name one hub differently — fixed with the same change; both now name the hub's own directory.
- fix-proposal, LOW: a launch entry's `Hub` may not be a hub path — dismissed after reading: `claudecli/cli.go:324` sets it from `location.HubPath`, the hub path.
- fix-code-consistency, LOW: the `fallback_cap` comment in `template.yaml` still said the refusal names sessions by kind — fixed.
- fix-proposal, cosmetic note on `running A, B and reserved none` — dismissed: no change asked, the text reads correctly.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
