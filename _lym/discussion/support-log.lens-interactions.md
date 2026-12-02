```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, then checked the acceptance criteria against the decisions they touch.

**Findings**

1. BLOCKING — D8 × D10 (the seven-day window). The forecast is "used plus the active launches' rates times the hours to reset", and it applies to every binding window, seven_day included. Projecting today's burn over a seven_day window that resets days away overshoots 85% for almost any active load.
   - Example: 50% used, reset in 120 h, one session at 0.5 points/h gives 110%. A second run is refused.
   - D10 holds every dobby start on that refusal, so pacing blocks starts for most of the week.
   - D9's "seven_day resets first" ordering cannot help, because no account admits.

2. BLOCKING — D8 × D10 (reservations in the forecast). D10 says a reservation lets two hubs' dobbies "see each other's". D8 counts reservations only for an account with no rate. A measured account's forecast sums only active launches, so two dobbies admitting at once both pass on the same headroom. A reservation also stays invisible to the forecast until its run's first status line call, after a message update. D8 must add every open reservation's kind rate to the burn.

3. MEDIUM — D10 × D9 (which account the reservation holds). Under `auto`, D10 reserves on "any hub letter's account", but D9 picks anew at the first row's launch and may choose another account.
   - The reserved account keeps a phantom reservation for 10 minutes.
   - The account D9 picked runs an unreserved session.
   - The status line take-over is keyed by launch id, which the dobby's reservation does not know.
   - The record needs to say how the reservation names its account, how the launch consumes it (D9 honours the reserved account for the run's first session), and what key matches it.

4. MEDIUM — D13 × D11. D11 says task_account, when unset, follows account. D13's verb writes `beam.account` in the prime or a beam to move the orch. For a place without task_account, that moves every task under it too, which contradicts D13's bound that "the tasks' accounts stay as they are". The tier1 criterion "leaves task_account unchanged" passes while the tasks' effective account changes. One fix: D13 writes the old effective value into task_account first when it is unset. Otherwise the bound must be restated.

5. MEDIUM — D12 × D9 (orch under `auto`). D9 picks anew at every fresh launch, and D12 relaunches an alive orch whenever its launched account differs from what its setting "resolves to now". An `auto` orch therefore gets a resume relaunch at a beam-up whenever the forecast ordering has shifted. That is churn with no account fault behind it. D12 should compare only for a letter setting, or for `auto` only when the launched account is no longer a usable hub account (unmapped, unregistered, no login or blocked).

6. MEDIUM — D9 × the usage-limit relaunch (resumes). D9 says "a resume stays on the account its run directory records" and keeps "today's usage-limit handling", which switches a limited session to another account and resumes there, carrying the transcript. The two rules contradict each other. That switch also writes the worktree row, which D9 makes display-only, so it is unclear what drives the switched relaunch's account. Fix: state that the usage-limit relaunch is the one resume that moves accounts, and that it takes D9's pick, excluding the blocked account.

7. MEDIUM — D4 × D3 (login by letter). D3 refuses a launch on a letter whose directory holds no login. D4's `lym claude login A` resolves the letter "through D3", so a first login, the verb's whole purpose, would be refused. D4 needs to state that `login` skips the login check, and that only `run` keeps it.

8. MEDIUM — D1 × D3 (letter list, old values, walk order). The template list is `[A]`, and D1 reads an old `2` as `B`. D3 refuses a letter the hub's list lacks. Until D1's walk adds B to the list, every launch whose setting reads as B is refused. That window includes a walk held by uncommitted changes in the prime's files and an older build on another machine. The tier0 criterion "reads 2 as B, and refuses a letter the hub's list lacks" names the very pair that collides. Fix: a letter derived from an old number is admitted even when the list lacks it, or the read-time default list covers every registered number's positional letter.

9. MEDIUM — the D2 acceptance criterion against D2 itself. The criterion says "a hub base file holding claude.registered_accounts loads it as absent with the retired-key warning". D2, and the code today, admit the retired key only in the machine layer; the default and worktree layers refuse the key outright. The criterion should name the machine file.

10. LOW — D1 × D9 (no worktree). D1 has an engine told no worktree resolve `auto` "over the machine's registered accounts". D9's pick runs "among the hub's letters", which do not exist without a hub. D9 should state the no-hub candidate set: every registered number.

11. LOW — D1 (rename in `run_settings`). The walk renames account values "in the board's `run_settings`", but no layer lets `run_settings` hold the account; the account field holds it. That clause is a no-op and can go.

**Pairs checked**

| Pair | Result |
|---|---|
| D1–D2: no-login refusal and registry seed | held |
| D1–D3: positional reading of old numbers and default list | broken (8) |
| D1–D9: no-worktree auto | broken, low (10) |
| D1–D11: walk and task_account | held, since there are no old values |
| D1–D13: walk and config-verb commit of beam.yaml | held |
| D2–D3: unregister while a letter maps to the number | held, launch refused with a way forward |
| D2–D5: register/unregister and launcher reconcile | held |
| D2–D6/D7: unregister leaves records | held |
| D2 criterion vs D2 | broken (9) |
| D3–D4: login by letter | broken (7) |
| D3–D9: pick among hub letters, one per number | held |
| D3–D14: two letters on one number shows the first letter | held |
| D4–D7: operator session status line and kind | held |
| D4–D10: operator session not held | held |
| D6–D9: machine-wide block skips blocked accounts | held |
| D6–D15: overview reads the machine store | held |
| D7–D8: 10-minute active span and sample spacing | held |
| D7–D10: reservation take-over by first status line | broken (3) |
| D8–D9: room ordering | held |
| D8–D10: seven-day projection | broken (1) |
| D8–D10: reservations in the forecast | broken (2) |
| D9–usage-limit relaunch | broken (6) |
| D9–D12: auto orch churn | broken (5) |
| D9–D14: row records latest pick | held |
| D11–D12: orch ignores task_account | held |
| D11–D13: setting account moves untouched tasks | broken (4) |
| D12–D13: cycle request then resolved launch | held, apart from (5) |
| Constraint PATTERN-config-layers vs D1's walk | held |
| Constraint PATTERN-config-layers vs D3's positional default | held |
| Constraint PATTERN-shuttle-provider-seam vs D10 (dobby through the capability) | held |

Further tool calls: none.
