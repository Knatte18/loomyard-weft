```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I ran each function and branch the diff adds or changes on concrete inputs and checked the result.

**Per function or branch, the case run, and the result**

- `fallbackCapHolds` (forecast.go). Go reads `!read || A && B` as `!read || (A && B)`. Correct in every case:
  - `rated` true returns false, the same as the old `!f.rated` guard.
  - No five-hour reading (read=false) returns true, so the cap holds as the doc says.
  - Live reading whose reset has passed returns false, so the cap lifts as before.
  - Live reading at 1 % with `fallbackFrom` 50 returns false, so the cap lifts.
  - Live reading at exactly 50 with `fallbackFrom` 50 returns true (`>=`), so the cap holds, matching "used to at least".
  - Live reading at 0 with `fallbackFrom` 0 returns true, so the cap holds at any use, as the docs say.
  - Usage holds a seven-day window but no five-hour one (a plan without that window): read=false, so the cap holds. That is unchanged from the old code, where `fiveHourResetSinceRead` returned false and the cap held, and it matches the doc's "An account with no five-hour reading stays under the cap".
- `refusalUntil`, the fallback branch: active 2, reserved 0, cap 2, live reading at 60 gives "…takes: running build in models, build in models and reserved none". Correct. The count and the place lists come from the same predicates (`activeOn` and `openOn` against `activeLaunches` and `openReservations`), so the count always equals the number of places named. Correct.
- `forecastAccount`, the place loops: an empty ledger leaves both place lists nil, so `placesText` gives "none". A Taken reservation that is still open is counted in both `reserved` and `reservedPlaces`, which is consistent. Correct.
- `reservation.openOn` and `ledgerEntry.activeOn` hold the same predicates as the inline conditions they replace (zero LastActivity is excluded, `<= activeSpan`, `< reservationLapse`). Correct.
- `hubName`: an empty path gives ""; "/hubs/models" gives "models". `ledgerEntry.Hub` is the hub path, set from `StatusLineCall.Hub`, which `shuttleengine/accountkeeper.go:189` documents as the hub's path. Correct.
- `hubNameOfAccountDir`: "/hubs/models/_bolt/.lym/claude-accounts" gives "models", since `ClaudeAccountsDir` is `BoltDir(hub)/.lym/<name>` (hubpaths.go:52, 98, 112). An empty input gives "". Every production `AccountDir` is built by `fabriclayout.ClaudeAccountsDir` (beamcli/deps.go:106, hubgeom/engineworktree.go:26), so the three `Dir` hops always land on the hub. Correct.
- `placeText`: an empty kind gives "unnamed"; an empty hub gives the kind alone; hub plus worktree gives "build in models/t1"; hub without a worktree gives "build in models". Correct.
- `placesText`: nil gives "none"; two places are joined with ", ". Correct.
- `resolvePacing`, the `fallback_from` check:
  - NaN makes `!(NaN>=0 && NaN<=100)` true, so the value is refused.
  - -1 is refused; 100 is accepted; +Inf is refused (it is over 100).
  - A missing key resolves through `LoadOrTemplate`'s template fill to 50, not 0. `resolvePacing` is the only code that builds `pacingSettings` (pacing.go:87), so no other builder leaves `fallbackFrom` at 0.
  
  Correct.
- `openReservations` after the refactor gives the same result as before. Correct.

**Findings**

None in this lens. Every changed function and branch gave the right result on the cases above, and no error path was added that could swallow or misreport an error.

Outside this lens: `hubNameOfAccountDir` hard-codes the depth of the hub layout outside `fabriclayout`. That is for the code-affected-set lens or the handler to weigh, as a possible PATTERN fit question.

**Tool calls**

1. Grep for `pacingSettings{` and `resolvePacing(`: to confirm that no builder of `pacingSettings` other than `resolvePacing` leaves `fallbackFrom` at zero. The manifest held only the definition.
2. Read of `accountverbs.go` 370–415: to see where `ledgerEntry.Hub` comes from (`call.Hub`). The manifest held only line 411.
3. Grep in `shuttleengine` for the doc comment of `StatusLineCall.Hub`: to confirm it is the hub's path and not an account directory.

I created no throwaway repository.
