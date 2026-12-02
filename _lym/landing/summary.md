# Order the Claude account pick by a forecast from measured rates

The `auto` account pick used to take the account whose quota a reset would discard fastest.
It knew nothing of what the sessions already running on an account burn,
so two busy sessions could drive one account into its five-hour limit while another sat idle.
The pick now forecasts each window from measured rates and admits a session only where the forecast stays under a target.

## Admission

An account admits one more session of a kind and model when no usage limit blocks it,
and, with pacing on, every window it reports forecasts at most `claude.pacing.target` (85 %) with the session added.
A window's forecast is its use plus its burn times the time to its reset, counted up to a five-hour horizon.
The burn is the summed rate of the account's active launches and its open reservations, plus the new session's own.

Rates come from the account's sample log over `rate_span` (1 h):
per kind and model, else per kind, else for the account.
A rise between two samples is shared among the launches active at the later one,
and counts only when both samples hold an active launch and the same window reset.
A key active under `minimum_active_time` (15 m) has no rate, and a rise under one point counts as one.
An account with no rate admits up to `fallback_cap` (2) sessions.
A passed reset reads fresh, and a window an account never reported never refuses.

Each launch now writes a reservation for its session under its launch id.
The launch's first status line call drops it, and an unstamped one lapses after ten minutes,
so two launches picked in the same minute count each other.

## Order

One algorithm ranks the candidates over named factors, on account numbers only:
a blocked account last by block end, then admitting accounts first, then the higher weighted total, then the lower number.

- `weekly_spend`: the weekly headroom the five-hour windows can still reach before the weekly reset, over the hours to it.
  An earlier weekly reset ranks first, and weekly quota past reach counts as lost.
- `window_room`: the target less the five-hour forecast with the session, over the horizon.

With pacing off every unblocked account admits and the most room left ranks first.
The usage-limit switch takes the first other unblocked account of the same order.

## Settings

`claude.pacing` holds `enabled`, `target`, `rate_span`, `minimum_active_time`, `fallback_cap`, `horizon` and a weight per factor.
Every key is a machine key.
A `rate_span` over 24 h, the age past which samples are pruned, is refused at load naming the key and the limit.
An unknown factor in `weights` is refused too.
The minimum active time, the fallback cap and the horizon are keys rather than constants, so every threshold is tunable in one place.

## Explaining a pick

Each pick appends a record to the machine's session ledger:
its time, kind and model, and per candidate the factors with their inputs, scores and weights, the total, the admission and whether it was chosen.
Pick records are pruned after 24 h.
`lym claude account show --explain` prints the latest picks, newest first.

## Views

- `lym claude account show` names accounts by letter and number, such as `A, B [1]`,
  with each account's admission or the reason it refuses, each window's forecast, and its active launches per kind.
- A beam's window and `lym beam status` carry an accounts block:
  per account its windows' use, reset, reading age and forecast, an absent window named, a stale reading marked, and a block named.
- The README's Settings rows read the machine-wide usage record and name accounts by letter and number, with the same facts.

The account capability gains `AdmitAccount`, `AccountOrder` and `ExplainPicks`,
and its overview carries each account's number, letters, block and forecasts.

## Tests

New tests pin the rate measurement, the admission against each worked example (82 % admitted, 114 % refused, the seven-day window at 60 % and 70 %),
a reservation in the burn, the fallback cap, pacing off, the candidate order, the pick record,
the rate-span refusal at load, the reservation's life in the ledger, and the overview block's lines.
The pick, overview and show tests follow the new order and formats.

## Merge danger

**Door:** two-way
**Blast radius:** accounts
