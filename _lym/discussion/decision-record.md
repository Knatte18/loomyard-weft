## Goal

The auto pick orders Claude accounts by a forecast from measured rates, shown in the overview, lym beam status and lym claude account show

Takes: account-usage-ledger's readings, ledger and samples
Delivers: D8 whole: rates per kind and model, kind and account over the rate span with the minimum active time, the burn, the forecast at the five-hour horizon, admission against the target, the fallback cap of 2, claude.pacing.enabled, target and rate_span as Machine keys with rate_span refused past the pruning age. It fixes the reservation record in the ledger, {id, account, kind, model, written or renewed time, lapse 10 minutes}, and counts open ones in the burn; account-pick-admission writes it. It also builds D9's candidate order and its removal of the expiring-quota pick: today's auto pick takes the forecast order. D15 whole: an account block in lym batten overview and lym beam status, each registered account with its letters and number, each window with use, reset, reading age and forecast, an absent window named, a stale reading marked, a block named; lym claude account show by letter and number with the forecast and active launches per kind; the README's per-account Settings rows read the machine-wide store
Exports: the capability's admit check for an account, kind and model, the candidate order and the account overview with forecasts, which account-pick-admission uses

## Scope

The part changes these packages:

- internal/shuttleengine/claudeengine (about 950 changed lines)
- internal/battencli (about 200 changed lines)
- internal/beamcli (about 60 changed lines)
- internal/boardengine (about 120 changed lines)
- internal/hubgeom (about 40 changed lines)
- internal/claudecli (about 30 changed lines)
- internal/shuttleengine (about 40 changed lines)

## Decisions

### D8 — The forecast: measured rates per kind and model, burn over a five-hour horizon

**Decision:** From two consecutive samples of one account in one window period that both hold an active launch (D7),
the rise in used percentage is shared equally among the launches active at the later sample.
A key's rate for a window is its summed share of the rise over the rate span divided by the summed active time of its launches in that span, in points an hour per launch,
and never less than one point divided by that active time, so a span in which the percentage did not tick bounds the rate rather than zeroing it.
Keys run first by kind and model, then by kind, then for the whole account;
the first key whose launches' active time within the rate span reaches the minimum active time, 15 minutes, gives the rate, and a launch none of whose keys reaches it has no rate.
An account's burn in a window is the sum of the rates of its active launches and of its open reservations (D10); one with no rate adds nothing.
A window's forecast is its used percentage plus the burn times its horizon: the hours to its reset, capped at five hours.
A window whose reset has passed counts as fresh: 0% used, its whole length left.
A window an account with readings never reported is one its plan lacks and never binds.
An account admits one more session of a kind and model when, in every window with a reading, the forecast with that session's rate added stays at or under the target;
this check always applies.
An account none of whose keys reaches the minimum active time also admits only while its active launches and open reservations number fewer than 2, a named constant.
claude.pacing.enabled (default true), claude.pacing.target (default 85, percent) and claude.pacing.rate_span (default 1h) are Machine keys in the hub's machine layer;
a rate_span over D7's pruning age is refused at config load, naming the key and the limit.
Each hub's admissions and picks apply its own values, and with pacing off every account admits and D9 orders by room alone.

**Rationale:** The operator asked for each five-hour window to reach about 80–90% at its reset, estimated from real data, treating every account alike so one mechanism serves a Max and a Team account; the entry asks for pacing's switch and rate span as keys.
The five-hour horizon lets the seven-day window refuse only a burn that would pass the target within the next five hours, so the week is spent rather than hoarded, while D9 orders it.

### D15 — The overview, `lym beam status` and `lym claude account show` show each account's quota

**Decision:** `lym batten overview` and `lym beam status` show every registered account of the machine: its number and the letters this hub maps to it,
each window its plan has with the used percentage, the reset time, the reading's age and the forecast at the horizon;
a window the plan lacks named as absent, a reading older than its window marked stale, and an active usage-limit block named.
`lym claude account show` names each account by letter and number and adds the forecast and the active launches per kind.
The README's per-account Settings rows read the machine-wide store and name the account by letter and number.

**Rationale:** The operator looks at the overview and beam status, and a plan with no five-hour limit must read as such rather than be left out.

### Added after Discussion (parent, 2026-12-02): Lettered accounts wait for config-version-skew

Decision: This motif is not ordered after config-version-skew, since it lands no code. When raddle splits the Sketch, every part that writes a letter to a board entry or beam.yaml depends on config-version-skew while that task is not landed, so no older build on another machine meets a lettered account it refuses. The Open risks line on it goes.

Rationale: config-version-skew is a draft task the operator has not released; ordering a design-only run after it would stall the design, while ordering the code parts after it closes the gap where it arises.

### Added after Discussion (arbiter, 2026-12-02): F15: the config-version-skew gap is closed by ordering the code parts, and its Open risks line goes

Decision: This design run is not ordered after config-version-skew (T7). When the Sketch is split into code parts, every part that writes a letter to a board entry's account field or to a beam.yaml (D1's walk and value rename) depends on config-version-skew while that task has not landed, so no older build on another machine meets a lettered account it refuses. As the entry 'Lettered accounts wait for config-version-skew' already states, delete the Open risks bullet that begins 'D1's walk writes letters that an older build on another machine refuses until it updates' in full, with no replacement line.

Rationale: config-version-skew is a draft task the operator has not released, and this run lands no code, so ordering the design after it would stall the design; ordering the code parts that write letters after it closes the gap where it arises. Recording the deletion as a named edit lets the next round's fixer remove the stale bullet without asking again.

### Added after Discussion (operator, 2026-12-02): One easily changed pick algorithm over named factors

Decision: The account pick is one algorithm in one place, one function or table, that takes the factors below as named inputs, so adding a factor or changing its weight is a small edit there and nowhere else.
The factors the operator steers by:
spend every account's weekly quota before its reset, the earliest weekly reset first;
spread that spending over the week's five-hour windows, pacing each window to end near the target and never overloading one;
count weekly quota that the five-hour windows cannot reach before the weekly reset as lost, not as headroom;
pick an account whose window has reset from the first launch after the reset, never from a stale reading.
The algorithm is the same on every machine; what varies per machine is its input, the machine's registered numbered accounts and its Machine pacing keys.
It works on numbered accounts, the holders of the quota, never on letters:
a hub's letters map to numbers per machine, and two letters that map to one number, such as A and B both to account 1, are one account with one quota, counted once in the burn and the forecast.

Rationale: The operator steers accounts by these factors by hand today and expects to change them; one small algorithm keeps that change cheap.

### Added after Discussion (operator, 2026-12-02): The pick is tuned from config and explains each choice

Decision: Every weight and threshold the pick algorithm reads is a Machine key under `claude.pacing`, classified in claudeengine's `ConfigSpec` with its default, so tuning it is a `lym config` change that takes effect at the next pick, with no landing or deploy; only a new factor changes code.
Each pick writes one record to the session ledger: the time, the kind and model asked for, and for each candidate account its number, every factor's input and score, its total, and whether it admitted; the chosen account is marked.
`lym claude account show --explain` prints the latest picks from those records, newest first, each candidate with its factor scores, so the operator sees why an account was chosen.
The pick records are pruned with the ledger's other records at D7's pruning age.

Rationale: The operator expects to tune the algorithm over many iterations; config keys make each iteration cheap, and the recorded factor scores show what to tune.

## Constraints

- PATTERN-config-layers: every new key goes through `configengine` and is classified in its module's `ConfigSpec`; claude.account_numbers and the pacing keys are Machine keys, and claude.account_letters is refused in the worktree layer.
  The value rename of D1 runs in `hubreconcile`'s walk on every walk, its value-rename step extended to each board entry's `account` field,
  never in a machine file, which no reconcile touches.
- PATTERN-config-layers: beam.task_account is read only through `dobbyengine`'s one lookup, and the hub's default beam.yaml takes it no more than it takes account.
- PATTERN-lym-files: the machine-wide registry, usage store, session ledger and sample log are named only by `internal/lymdirs` under the per-user lym state directory; their locks come from `internal/lock`.
- PATTERN-tolerant-records: the registry, ledger, sample log and usage records are Go-written JSON read through `internal/state`, never refusing an unknown key.
- PATTERN-shuttle-provider-seam: the forecast, pick, ledger and admission live in `internal/shuttleengine/claudeengine`; dobby, batten and board reach them only through `shuttleengine`'s account capability.
  The registry, the launched-account record and the usage store reach `lym machine start`, `orchcli` and the overview only through that capability.
- PATTERN-child-processes: D4's `claude` child is logged and waited on.
- PATTERN-daemon-wakeups: a task waiting for account room is re-checked on dobby's own pass and adds no wait loop.
- PATTERN-refusal-way-forward: every new refusal names its way forward.

## Auto-mode assumptions

- The pacing target's default, 85% (D8), is the middle of the operator's 80–90%.
- A letter absent from the machine's map maps to its position (D3).
- The minimum active time's default, 15 minutes (D8), is a quarter of the rate span's default.
- Register creates a missing account directory and its links (D2).

## Open risks

- The equal share among active launches spreads a heavy row's burn over a light one in the same sample; the per-kind means separate them only as samples accumulate.

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - launch-path-writes-reservations-out-of-scope (class scope, severity MEDIUM, open in rounds 1)
  - overview-omits-accounts-block (class consistency, severity MEDIUM, open in rounds 1)
  - switchaccount-doc-describes-removed-pick (class consistency, severity MEDIUM, open in rounds 1)
  - template-comment-describes-removed-pick (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- tier0: an account at 50% with 4 hours to its five_hour reset and 8 points an hour per run admits a first run, forecast 82%, and refuses a second, forecast 114%; an open reservation counts in the burn;
  a seven_day window at 50% resetting in 120 hours with 2 points an hour per run admits a first run (forecast 60%) and a second (70%), where projecting to its reset would forecast 290% and refuse;
  a rise between samples of which one holds no active launch is attributed to no key; a passed reset reads fresh, an unreported window never binds;
  an account whose samples show a rise of 0 over less than the minimum active time admits two sessions and refuses a third; an account at 95% with no rate refuses;
  two launches of one key active together for an hour over a 16-point rise rate the key at 8 points an hour;
  a key with 20 minutes' active time and no rise rates a session at 3 points an hour, not 0;
  a rate_span over the pruning age is refused at load; and pacing off admits all (D8).
- tier0: the overview's account block names an absent window as absent, marks a reading older than its window stale, and shows letter and number (D15).
- Review: `lym claude account show`, the overview and `lym beam status` name each account by letter and number and show the forecast (D15).
