---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/forecast.go#rateOf
    summary: A key that met the minimum active time with zero rise takes the whole account's average rate, which carries other keys' rise from other times, so a quiet key measured apart from a busy one is rated far above its own share and the summed burn overcounts.
    fix: "In `windowRates.rateOf` (forecast.go), when a kind-and-model or kind tally has `active >= minimumActive` and `rise == 0`, return `min(max(r.account.rise, 1)/r.account.active.Hours(), 1/tally.active.Hours()), true` instead of falling through: the lesser of the account's rate and one point over the key's own active time. Keep the fall-through for a key short of the minimum. Worked check: build alone 20 min rising 6, review alone 40 min rising 0, rate span 1h, gives review min(6, 1.5) = 1.5 where the diff gives 6; a dozen concurrent zero-rise keys of 20 min still get min(0.25, 3) = 0.25 each, 3 in total; the existing rows AKeyWhoseLaunchesSawNoRiseTakesTheAccountsRate (min(1, 2) = 1) and AKeyActiveTwentyMinutesWithNoRiseRatesASessionAtThreeNotZero (min(3, 3) = 3) keep their values. Add one TestMeasureRates row for the disjoint case with wantRate 1.5 taken from that worked example. Update the rateOf doc comment, the rate lines of the package doc.go and the rate paragraph of docs/reference/claude-accounts.md to state the bound."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/forecast.go#refusal
    summary: An account whose seven-day reading is already at 100 % and that has no recorded usage-limit block is admitted, and it can rank first because window_room scores its idle five-hour window high while weekly_spend only scores it 0.
    fix: "Two choices for the run's parent. (a) Accept the gap: such an account is admitted until a launched session hits the limit and `accountswitch` records the block, at the cost of one launch onto an exhausted account. (b) Refuse on a reached weekly limit, not on its forecast: in `accountForecast.refusal`, after the five-hour check, refuse when the seven-day window is not lacking and its `used` is at least 100, with a refusal text naming seven_day at its limit; add one TestAccountForecast_Refusal row (week(100), no five-hour reading past the target) that wants that refusal, and say in docs/reference/claude-accounts.md and doc.go that a seven-day window at its limit refuses while its forecast never does. Choice (b) reads the board entry's \"the weekly forecast never refuses a session\" as leaving a reached limit in; that reading is the parent's to confirm."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description calls the door two-way, but the diff changes what a config setting means and retires claude.pacing.target; once an operator sets claude.pacing.five_hour_target in a machine file, a reverted binary's ValidateMachine refuses that unknown path and the claude config no longer loads."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the line to `**Door:** one-way`. Leave `**Blast radius:** claude` as it is."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/accountconfig.go#checkAccountLayers
    summary: A machine file that still sets the retired claude.pacing.target reads as absent with no warning, where every other retired machine key of the module warns once with an --unset way forward, so an operator who tuned the old target silently gets 95.
    fix: "In accountconfig.go, have the machine-layer read that `checkAccountLayers` runs also detect `pacing.target` (for example a `Pacing struct{ Target yaml.Node `yaml:\"target\"` }` field read from the same machine document) and log once per file, through a sync.Map guard like `retiredAccountKeyWarnings`, that `claude.pacing.target` reads as absent, with the way forward `lym config claude --layer machine --unset pacing.target` and `--set pacing.five_hour_target=<value>`. Keep the account-specific sentence of `retiredAccountKeysText` out of this warning. Update the `LoadConfig` doc comment in config.go, which speaks only of a retired account key's warning. Unverified: that `configengine.Unset` accepts the dotted retired key `pacing.target` in the machine layer; I did not read `Unset`."
  - id: F5
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Tests
    summary: "The Tests section says the one total the target feeds moves from 90 to 110, but TestClaude_ShowAccounts's expected total also moves, from 0 to -5."
    fix: "In _lym/landing/summary.md's `## Tests` section, replace \"and the one total that the target feeds moves from 90 to 110\" with \"and the totals the target feeds move: the account overview's from 90 to 110, and the show line's from 0 to -5\"."
---

### [MEDIUM] A quiet key takes the account's average rate

**Location:** `internal/shuttleengine/claudeengine/forecast.go:103-113`

**Issue:** `measureRates` shares a pair's rise only among the launches at its later sample (`forecast.go:85-90`), so a key with active time and zero rise was active only in pairs where the whole account did not tick.
`rateOf` now hands such a key `max(account.rise, 1)/account.active`, an average over every pair in the span, the busy ones included.
With the rate span's samples showing a build alone for 20 minutes rising 6 points and a review alone for 40 minutes rising nothing, the review rates at 6 points an hour, where its own share is 0 and the old floor gave 1.5.
One build and three reviews then burn 36 points an hour against about 18 the samples bear out.
That is the overcount the board entry asks to remove, reintroduced for this mix; the concurrent mix the trailer targets is fixed correctly.

### [MEDIUM] An exhausted seven-day window admits and can rank first

**Location:** `internal/shuttleengine/claudeengine/forecast.go:209-226`

**Issue:** `refusal` no longer reads the seven-day window at all.
A usage-limit block is recorded only by `recordBlocked`, whose one caller is `accountswitch.go:54`, after a launched session hit the limit.
So an account whose weekly reading is already 100 % admits; with its five-hour window idle, `window_room` scores it (95 − 0)/5 = 19 against, for example, 9.7 for an account at half its week, and the pick and dobby take it first.
The diff's own `TestClaude_ShowAccounts` change moves its refusal from a full seven-day window to a full five-hour one, because a full week no longer refuses.
The board entry removes the weekly forecast from admission; whether a reached weekly limit stays in is the parent's call.

### [MEDIUM] The change description's door is two-way

**Location:** `_lym/landing/summary.md`, `## Merge danger`

**Issue:** The rubric names a change to what a config setting means as one that a two-way call cannot hold.
The diff retires `claude.pacing.target` and adds `claude.pacing.five_hour_target`.
`ValidateMachine` refuses a machine-layer path the template lacks unless a retired key covers it (`configengine/layers.go`), so a binary reverted to before this change refuses a machine file that sets the new key, and the claude config fails to load on that machine.

### [LOW] The retired pacing target is never warned of

**Location:** `internal/shuttleengine/claudeengine/accountconfig.go:72-125`

**Issue:** `warnUnknownKeys` skips the machine layer (`configengine/config.go:346-347`), and the module's own retired-key warning reads only the three account keys (`accountconfig.go:85`).
A machine file holding `pacing: {target: 70}` loads, `FillMissing` gives `five_hour_target` 95, and nothing tells the operator the tuned value is dropped, unlike every other retired machine key of the module.

### [NIT] The Tests section names one moved total where two moved

**Location:** `_lym/landing/summary.md`, `## Tests`

**Issue:** `TestClaude_AccountOverview`'s total moves from 90 to 110, and `TestClaude_ShowAccounts`'s from 0 to −5; the summary names only the first as "the one total".

## Rejected

- Missing test for a machine file that sets the retired `claude.pacing.target`: a failed load lands no wrong code, loses no data and corrupts no record, so it is a single-key case the rubric does not flag.
- A five-hour target of 100 lets admission reach the limit: the default of 95 keeps it under, and the operator may choose 100 on purpose; the board entry asks for the setting, not a narrower range.
- Retiring the key instead of shipping a move table under `PATTERN-config-layers`: the machine layer is never reconciled, so a move table cannot reach it, and the retirement fits the rule.
