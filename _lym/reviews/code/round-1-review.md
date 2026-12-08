---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/pickorder.go:84
    summary: The rescaled pick factors change what an already set claude.pacing.weights value does to the pick, and no reinterpretation or load warning flags such a value, as PATTERN-config-layers asks of a meaning change.
    fix: "Defer to the run's parent, who chooses one of two. (a) Accept the change as no meaning change of a hub config value: claude.pacing is a CategoryMachine key, and a configreg.Reinterpretation rewrites only the hub base file and never a machine file, so the rule's mechanism cannot reach where these weights are set. (b) Build the flag: add a claude Reinterpretation in internal/configreg/configreg.go that flags a hub base file setting pacing.weights, with a way forward naming the new scales, and have claudeengine's load warn once of a machine file that sets pacing.weights, the way warnRetiredPacingTarget in accountconfig.go warns of the retired target. Unverified: whether any hub or machine file in use sets claude.pacing.weights; this hub's claude.machine.yaml sets none."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:55
    summary: The Merge danger section calls the door two-way, though the diff changes what a claude.pacing.weights value means for the pick.
    fix: "In _lym/landing/summary.md's ## Merge danger section, set the line to **Door:** one-way, and add a sentence under ## Design decisions saying that a claude.pacing.weights value tuned against the old points-an-hour scales gives a different balance after this change. If the parent takes F1's choice (a), keep two-way and instead name in ## Design decisions why the weights' meaning counts as unchanged."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/pickorder.go:97
    summary: windowRoomScore normalises by the raw claude.pacing.horizon, which has no upper bound, so with a horizon past five hours an unused or lacking five-hour window scores horizon/5h, not the 1 that doc.go, template.yaml and claude-accounts.md state.
    fix: "In windowRoomScore, replace pacing.horizon.Hours() with min(pacing.horizon, statusLineWindowLengths[fiveHourWindow]).Hours(), so an unused window whose reset lies past the effective horizon scores 1 at any setting. Then the unconditional 'scores 1' in doc.go:179, template.yaml's window_room comment and docs/reference/claude-accounts.md:232 holds for a window with no session rate; leave the 'about 1' wording of the factor contract as it is."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/pickorder_test.go:67
    summary: The board entry asks for one test of A with an expired five-hour window and less weekly use picked ahead of B; the added row gives A no five-hour reading at all, and no TestOrderCandidates row pins an expired five-hour reading in the pick order.
    fix: "Add one row to TestOrderCandidates in pickorder_test.go, named for an account whose five-hour reading's reset passed and whose week is less used ranking first: account 1 holds windows(60, in(-time.Hour), 79, in(29*time.Hour)) and account 2 windows(1, in(4*time.Hour), 87, in(32*time.Hour)), want []int{1, 2}. Keep the lacking-window row, which pins the observed case."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:544
    summary: The overview says each factor is scored against an even pace, but window_room is scored as a share of the five-hour target over a share of the pacing horizon, which is no pace.
    fix: "In docs/overview.md, replace 'Each is scored against an even pace, so the account with more of its week left takes more sessions.' with 'Each scores about 1 at its even reference, so the account with more of its week left takes more sessions.'"
---

### [MEDIUM] Rescaled factors change what a set weight does, with no flag

**Location:** `internal/shuttleengine/claudeengine/pickorder.go:84`, `:97`

**Issue:** `window_room` falls by a factor of about 95 at the default horizon and `weekly_spend` rises by 1.68.
A configuration that set `claude.pacing.weights` against the old points-an-hour scales, for instance a large `weekly_spend` weight to make weekly headroom count, now gets a different balance with no warning.
The template's old text defined the weights against those scales: "every factor scores in points an hour".
`PATTERN-config-layers` asks a meaning change to ship a `configreg.Reinterpretation` that rewrites or flags the value.
That mechanism reaches only the hub base file, while `claude.pacing` is a `CategoryMachine` key (`config.go:88`) set in the machine layer, which no reconcile touches.
Whether the rule binds here is the parent's call; the `fix` offers both choices.

### [MEDIUM] The two-way door call misses the change to what the weights mean

**Location:** `_lym/landing/summary.md:55`

**Issue:** The rubric makes a `two-way` call a finding when the diff changes what a config setting means.
The diff changes what a `claude.pacing.weights` value does to the pick, so a revert restores the old scales under weights an operator may have retuned in between.
The description's `## Design decisions` says nothing of the weights' changed effect.

### [LOW] An unused window scores above 1 when the pacing horizon exceeds five hours

**Location:** `internal/shuttleengine/claudeengine/pickorder.go:97`

**Issue:** `five.horizon` is `min(resetsIn, pacing.horizon)` (`forecast.go:199`), and a fresh or lacking window's `resetsIn` is five hours (`forecast.go:191`).
`resolvePacing` (`pacing.go:78-89`) puts no upper bound on the horizon, so at `horizon: 10h` an unused window scores 10/5 = 2.
The comment at `pickorder.go:89` conditions the claim correctly, but `doc.go:179`, `template.yaml`'s `window_room` comment and `docs/reference/claude-accounts.md:232` state "scores 1" without that condition.

### [LOW] The entry's expired-window test is replaced by a lacking-window row

**Location:** `internal/shuttleengine/claudeengine/pickorder_test.go:67`

**Issue:** The entry's third point asks for one test of A "with an expired five-hour window and less weekly use than B" picked first.
The row `AnAccountWhosePlanReportsNoFiveHourWindowWithLessWeeklyUseRanksFirst` holds only a seven-day reading for A.
That matches the live data, where account 1's usage record and sample log hold no `five_hour` reading, but the case the entry names is not pinned in the pick order.
`AReadingWhoseResetPassedReadsFresh` (`forecast_test.go:208`) pins only the forecast.

### [LOW] The overview calls both factors scored against an even pace

**Location:** `docs/overview.md:544`

**Issue:** "Each is scored against an even pace" is true of `weekly_spend` alone.
`window_room` is a share of the five-hour target over a share of the pacing horizon, which `docs/reference/claude-accounts.md` rightly calls an even reference.

## Focus answers

- The first idea: the description's claim holds.
  `mergeUsage` (`accountstore.go:116`) keeps every window either side holds.
  `recordBlocked` keeps the windows, and `takeHubReading` merges, so no writer drops a stored reading.
  `forecastAccount` (`forecast.go:193-198`) reads a reading whose reset passed as fresh.
  A record that first meets the account while no five-hour window runs marks the window lacking until a five-hour reading arrives, which is the entry's own rule: "only a window the account has never reported is one the plan lacks".
  It now scores as full room in `window_room`, so the pick treats it as an unused window.
  The live records confirm the description: `usage/1.json` and the 657 samples of `samples/1.json` hold only `seven_day`.
  Nothing the entry asks for in its first idea is missing from the code.
- The requested test: see F4.
- The factor ranges: both are correct over the ranges tried, with no division by zero reachable.
  The one gap is a horizon past five hours (F3).
  Near a reset either factor grows without bound, up to the one-minute floor; that is the intended spend-before-loss ordering and was so before.
- A lacking five-hour window: its samples hold no `five_hour` pair, so its rates, burn and session rate are 0.
  Its horizon is `min(5h, horizon)`, so it scores 1 at the default, the same as a fresh read window and above any window with use.
- The changed fixtures: `TestClaude_SetAccount`'s added `"2": seven(10)` keeps the row's subject, auto resolving to B; without it account 1's 5% weekly headroom an hour from its reset wins at 9.4.
  `TestClaude_AccountOverview`'s new next pick, B at 135.4, recomputes from the fixture, and the test still checks what its name states.
- Merge danger: see F1 and F2.
- Figures and root cause: the `Root-Cause:` trailer names the defects the diff removes.
  Its "near 0.5" matches the observed pair, 0.41 and 0.72.
  Every expected figure in the changed tests recomputes by hand.

## Rejected

- The `Root-Cause:` trailer's and the description's "a value near 0.5" (code-affected-set's NIT): the observed old scores were 0.41 and 0.72, so the figure gives the scale fairly, and the root cause it names is right.
- code-affected-set's wording gap about the unconditional "scores 1": merged into F3, which fixes the code so the wording holds.
