---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/forecast.go#orchWeekRate
    summary: orchWeekRate counts a launch as an orch only when its kind equals agentname.RoleOrch, so a numbered orch strand's burn is attributed to nobody and the reserve shrinks too far
    fix: "In orchWeekRate, replace `launch.Kind == agentname.RoleOrch` with `agentname.MatchesRole(launch.Kind, agentname.RoleOrch)` (exported from internal/agentname, already imported by forecast.go), the matcher every other orch check uses (scope.go:155, usersetup.go:107). Add a row to TestHoldOrchReserve whose samples carry an activeLaunch{Kind: \"orch-2\", Model: \"opus\"} in place of the orch launch, used 99 and resetsIn 20h, expecting held. Unverified: whether any orch-N strand launches through claudeengine today; the main orch's role is exactly orch."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The change description calls the door two-way while the diff changes what claude.pacing.orch_reserve means, from the fixed hold limit to the least limit under a forecast one
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the `**Door:**` line to `**Door:** one-way`; leave `**Blast radius:**` as it is."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/forecast.go#orchWeekRate
    summary: The wall-time denominator starts at the period's first sample, up to a day back, even when the orchs on the account started minutes ago, so a just-started orch's need is diluted and the account is released near its limit
    fix: "In orchWeekRate, start the wall time at the earlier sample of the first pair that counts an orch (the first pair the loop does not skip) instead of period[0].At, and say so in the doc comment's wall-time sentence; hours before the first orch pair then no longer dilute the rate, while idle hours after it still count as zero. Add a TestHoldOrchReserve row whose samples, all in the current period, are sampleAt(20h, reset, week(80), buildOpus), sampleAt(10h, reset, week(80), buildOpus) and sampleAt(0, reset, week(82), orch, buildOpus), used 99, resetsIn 20h, expecting held: the first pair is skipped since its later sample holds no orch, the second gives the orchs 1 point over 10 hours, rate 0.1 and limit 98, where the current code measures over 20 hours, limit 99, and does not hold."
  - id: F4
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/forecast.go#orchWeekRate
    summary: The forecast counts the orch sessions of every hub on the account, not the hub's orchs the Goal names; the change description admits it, but no ruling accepts it
    fix: Leave the code in place and defer to the run's parent, who either accepts the machine-wide count, which only enlarges the reserve within the key's bound, or files a board note for a follow-up that records the hub in each sample's active launches so the forecast can filter by hub.
  - id: F5
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/accountverbs.go:236
    summary: The ShowAccounts line renders the orch rate through scoreText's two decimals, so a small measured rate prints as 0 points an hour beside a limit under 100
    fix: "In ShowAccounts, render forecast.orchWeekRate with strconv.FormatFloat(forecast.orchWeekRate, 'g', 2, 64) in place of scoreText, so a rate such as 0.004 prints as 0.004."
---

The diff makes the change the Goal asks for.
The orch accounts' hold limit is now 100 less the orchs' forecast need to the seven-day reset, never under `claude.pacing.orch_reserve`.
Every production caller of `holdOrchReserve` gets the limit through `orderCandidates`, so the pick, the reservation, the usage-limit switch, the admit order and `lym claude account show` all read the same limit.
No call site still compares against `pacing.orchReserve` directly.
The `TestHoldOrchReserve` rows each reach the expectation their name claims; each row's numbers distinguish the guarded behaviour from its removal.

### [MEDIUM] Numbered orch strands are not counted as orchs

**Location:** `internal/shuttleengine/claudeengine/forecast.go#orchWeekRate`

**Issue:** `sessionKind` records a launch's role as its kind, and the repository treats `orch-N` as an orch through `agentname.MatchesRole`.
The exact comparison drops such a launch's share of the rise, which understates the need and loosens the reserve.

### [MEDIUM] Merge danger door is two-way though a config setting's meaning changes

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The rubric makes a `two-way` call a finding when the diff changes what a config setting means.
A written `orch_reserve` of 85 used to hold the account past 85 always; it now holds it past 85 only while no orch rate is measured.

### [LOW] A just-started orch's rate is diluted by hours before it ran

**Location:** `internal/shuttleengine/claudeengine/forecast.go#orchWeekRate`

**Issue:** The denominator is `now - period[0].At`, and the log holds up to 24 hours of samples.
An orch that started 30 minutes ago on an account task sessions used all day reaches the minimum active time with its rate spread over about 24 hours, so its forecast need is far below its real burn.

### [LOW] Orchs of every hub count toward this hub's reserve

**Location:** `internal/shuttleengine/claudeengine/forecast.go#orchWeekRate`

**Issue:** A sample's active launches carry kind and model only, so the forecast cannot tell hubs apart.
The change description's design bullet admits the widening; the Goal names the hub's orchs, and no ruling records the departure.

### [NIT] The shown orch rate rounds small rates to zero

**Location:** `internal/shuttleengine/claudeengine/accountverbs.go:236`

**Issue:** `scoreText` rounds to two decimals, so the account show line can say the orchs measure 0 points an hour while the limit it states is below 100.

## Rejected

- PATTERN-config-layers reinterpretation for the `orch_reserve` meaning change: pacing is a machine-layer block, and a reinterpretation touches no machine file, so none can ship for it.
- `accountrow.go:221` and `:271` saying "past the orch reserve" (code-affected-set NIT): the phrase names the reserve as a concept, which stays true, and the changed comments use the same phrase.
- The refusal reading "X% used, past the X%" when both round to one tenth (code-correctness NIT): rare cosmetic output a person reads, with no reader in code.

## Focus verdicts

- Rate span: samples are pruned at `ledgerPruneAge`, 24 hours, in `appendSample`, not at `claude.pacing.rate_span`; the doc's "whole log" claim holds, and a short log measures over what it holds (F3 covers the start of that span).
- Edge cases: `minimum_active_time` must be a positive duration (`resolvePacing`), so a rated result always has at least two period samples and a non-zero span; a sample lacking the seven-day window is filtered out; the minimum, the earlier-week filter and the one-point tick are each pinned by a row.
- Floor reading: matches the Goal's "floor or cap"; every reader takes the same `orchLimit`.
- Docs, doc comments, template and show line agree on the rate, the floor and the no-rate fallback, and name the key in full.
- Test economy: one table test at the public reserve surface, no redundant rows; the refusal text and show line are human-read output and need no test.
- Commits: the single commit explains the rule; the share and one-point choices are argued in the change description, apart from F4.
