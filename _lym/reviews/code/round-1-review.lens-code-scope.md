```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the amended board entry's goal points and the `Added after Discussion` entries.

**Decisions (the answer key is the decision record alone)**
- G1: all of D8. Rates per kind and model, then kind, then account, over the rate span with the minimum active time; the burn; the forecast at the five-hour horizon; admission against the target; the fallback cap of 2; `claude.pacing.enabled`, `target` and `rate_span` as Machine keys; a `rate_span` past the pruning age refused.
- G2: the ledger's reservation record `{id, account, kind, model, time, 10-minute lapse}`, with open reservations counted in the burn. The entry says "account-pick-admission writes it".
- G3: D9's candidate order and the removal of the expiring-quota pick, so today's auto pick takes the forecast order.
- G4: all of D15. The account block in the overview and `lym beam status`; `lym claude account show` by letter and number with the forecast and active launches per kind; the README's per-account rows reading the machine-wide store.
- G5: the exports: the admit check, the candidate order, and the overview with forecasts.
- A1 (parent): lettered accounts wait for config-version-skew.
- A2 (arbiter, F15): the same gap, plus deleting an Open risks line.
- A3 (operator): one pick algorithm over named factors, on numbers and never letters.
- A4 (operator): every weight and threshold is a Machine key under `claude.pacing`; each pick writes a ledger record; `--explain` prints them; the records are pruned at the pruning age.

**Per change, what it traces to**
- `forecast.go` (rates, burn, forecast, refusal, fallback cap, fresh and lacking windows) → G1.
- `pacing.go`, the `config.go` pacing field, `ConfigSpec` `pacingKey: CategoryMachine`, the `LoadConfig` `resolvePacing` call and the template `pacing:` block → G1. The `minimum_active_time`, `fallback_cap`, `horizon` and `weights` keys → A4.
- `reservation` type, `Reservations` map, `openReservations`, the first stamp dropping the reservation, and pruning in `recordLaunch` → G2.
- `reserveLaunch` called from `Prepare` and `OpenLaunch` (writing a reservation on every launch) → none. G2 gives that writer to another task (finding 1).
- `pickorder.go` (`pickFactors`, `weekly_spend`, `window_room`, `roomOnly`, `orderCandidates`) → G3 and A3.
- `pickRecord`, `recordPick`, `Picks` pruning, `ExplainPicks`, and `--explain` in claudecli → A4.
- `accountpick.go` rewrite (`expiringQuota` removed, `pickAccount` taking the order), plus `accountrow.go`, `accountenv.go`, `accountswitch.go` and the `ResolveAccount` rewiring → G3.
- `accountadmit.go` `AdmitAccount` and `AccountOrder`, and the `shuttleengine/accountkeeper.go` interface and types → G5.
- `accountUsageOf`, the `AccountOverview` and `ShowAccounts` rewrites, and `accountLabel` → G4.
- `battencli` `overviewaccounts.go` and the `overview.go` wiring, plus the beamcli `Accounts` section → G4.
- `hubgeom.ReadAccountOverview` → forced by G4, giving the overview and status one reader through the capability.
- boardengine `HubAccount` gaining `BlockedUntil`, and `HubAccountWindow` gaining `Absent`, `Stale` and `Forecast` → the fields are forced, because `hubgeom` converts `boardengine.HubAccountWindow(window)` directly from `shuttleengine.UsageWindow`. Rendering block, stale, absent and forecast in README cells goes past G4's README clause (finding 2).
- `docs/reference/claude-accounts.md`, the doc.go edits in claudeengine, beamcli, boardengine, claudecli and hubgeom, and the cobra `Long` text → forced docs.
- Test edits in `accountletters_test.go`, `accountverbs_test.go`, `prepare_test.go` and `config_test.go`, and the new test files → forced by the traced changes, or they pin them.
- The `activeLaunch{}` arguments in `PickAccount`, `SetAccount` and `launchConfigDir` → forced by the signature change.

**Per decision, what builds it**
- G1: `forecast.go`, `pacing.go`, `config.go` and `template.yaml`. Built.
- G2: the ledger fields, `openReservations`, the drop at first stamp and pruning. Built. No renewal path exists, but renewal belongs to the writer, which is another task.
- G3: `pickorder.go` and the `accountpick.go` and caller rewiring. Built.
- G4: `battencli`, `beamcli`, `ShowAccounts`, boardengine and hubgeom. Built.
- G5: `AdmitAccount`, `AccountOrder` and `AccountOverview`. Built.
- A1 and A2: no code asked for. The diff writes no letter to a board entry or `beam.yaml`, so the ordering on config-version-skew is not triggered. Satisfied.
- A3: built in `pickorder.go`. It works on `numberedAccount` candidates from `hubCandidates`, which holds each number once. A reset window reads fresh in `forecastAccount`.
- A4: built in `pacing.go` and `template.yaml` (keys), `pickRecord`, `recordPick` and `pruneRecords` (records), and `ExplainPicks` with `--explain`.

**Findings**

1. MEDIUM, scope, `internal/shuttleengine/claudeengine/claudeengine.go:242` and `internal/shuttleengine/claudeengine/command.go:508` (with `reserveLaunch` at `sessionledger.go:48`).
   The diff writes a reservation on every launch. The amended entry fixes only the record and its count in the burn, and gives the writer to account-pick-admission ("It fixes the reservation record in the ledger … and counts open ones in the burn; account-pick-admission writes it."). No change the entry asks for needs that writer: the burn reads the reservations, and a test can seed them. Commit e89ae6733 adds the writer, and no commit carries a `Pattern-Departure:` trailer.
   Evidence: decision-record `## Goal` "Delivers" line; diff 009 at `claudeengine.go` +413 and `command.go` +435.
   Fix: drop the `reserveLaunch` calls from `Prepare` and `OpenLaunch`, with `reserveLaunch` itself and the test of it, and leave the writer to account-pick-admission. If the writer is wanted now, the run's parent has to rule on it.

2. LOW, scope, `internal/boardengine/beammodes.go:395-416`.
   The README's per-account Settings cells now show a block, an absent window, a stale reading and a forecast. For the README, G4 and D15 ask only that the rows read the machine-wide store and name accounts by letter and number. The fields are forced by the type conversion; rendering them in the README is not.
   Evidence: decision-record D15, "The README's per-account Settings rows read the machine-wide store and name the account by letter and number"; diff 004, `accountUsageText`.
   Fix: render only what D15 asks for in the README rows, or get the parent to rule the extra facts in scope.

Tool calls: none. My context already held every file my procedure needed.

No throwaway repositories created.
