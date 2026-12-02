```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens over `decision-record.md`. I checked each pair of decisions that act on the same state, then checked each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D7 × D10 (status line ids against the reservation id): broken.
- D8 × D10 (burn includes open reservations, which have no rate key): broken.
- D9 × D10 (first launch takes the reserved account, the reservation lapses after 10 minutes): broken, LOW.
- D9 × D12 / D13 ("the one resume that moves" against the orch's resume relaunch on a new account): broken.
- D1 × D9 (every launch on a numbered account, against a resume staying on its recorded account): broken.
- D9 × D11 × D13 (hand-set pin against a row a pick writes, and rows written by older builds): broken.
- D11 × D13 (freezing an inherited account into task_account): broken, LOW.
- D7 × D12 (an orch that passes the check keeps a status line from before the change): broken.
- D8 internal × D9 (the rule for an account with no rate against the forecast check, which then feeds the order): broken.
- D7 × D8 (a sample from a call with no `--launch` has zero active launches): broken, LOW.
- D7 × D8 (24-hour pruning against the configurable rate_span): broken, LOW.
- D1 × D3 (legacy number read as a letter, against the machine's letter map): broken, LOW.
- D12 × D13 (account set relaunches through D12's resume relaunch): held.
- D12 × D9 (an `auto` orch is checked for usability, not re-picked): held.
- D6 × D9 (block read from the machine store and the per-hub record, and the pick skipping blocked accounts): held.
- D6 × D7 (status line merges into the machine-wide store): held.
- D2 × D3 (registry is machine-wide, and launches on unregistered numbers are refused): held.
- D2 × D5 (machine start brings launchers in line with a seeded registry): held.
- D3 × D4 (login skips the login check, run keeps it, letter needs a hub, number needs only the registry): held.
- D9 × D10 under a letter (dobby refuses, while a running run falls back to most room): held, since they act at different stages.
- D9 × D10 usage-limit relaunch: held.
- D1 × D11 (walk renames account values, and task_account is new and lettered only): held.
- D9 × D14 (row records the latest pick's letter and number for display): held.
- D8 × D15 (overview's forecast uses each hub's own pacing keys): held.
- Criteria D1, D3, D9, D11 against their decisions: held. Criterion D8's seven_day case: broken. Criterion D10's "first status line call removes it" depends on the D7 × D10 break.
- Constraint PATTERN-shuttle-provider-seam × D5 and D12: broken, LOW.
- Constraints PATTERN-daemon-wakeups × D10 and PATTERN-config-layers × D3/D8: held.

**Findings**

1. MEDIUM, consistency. D7 / D10 (decision-record.md:103, :151–152). D7's status line form carries only `--launch <id>`, the launch's own id. D10 has the first launch "pass the id", meaning the reservation's own id, on its status line so that the first call removes the reservation. No flag carries a reservation id, and nothing says the launch id equals the reservation id, so the criterion "the run's first status line call removes it" (:248) cannot be met as written.

2. MEDIUM, design. D8 / D10 (:120, :151). D8 adds "the rates of its open reservations" to an account's burn, and rates are keyed by kind and model. D10's reservation carries only "its own id and account", so no key exists to look up the reservation's rate. It would fall back to the account-wide mean, or to nothing. The criterion "an open reservation counts in the burn" (:246) has no defined value.

3. MEDIUM, consistency. D9 against D12 and D13 (:139, :176, :188). D9 says "The one resume that moves is the usage-limit relaunch". D12 relaunches a failing orch "with a resume on a freshly resolved account, carrying the transcript", and D13 resumes the orch on a new account. That makes two more resumes that move, contradicting D9's rule; the transcript lookup that D9 says reads the run's record must also follow them.

4. MEDIUM, design. D1 against D9 (:28, :138). D1 says every launch runs on a registered numbered account. D9 says a resume stays on the account its run directory records. A task run started before the upgrade has `account.json` recording `default` (accountenv.go:56–58, :111–113), so its resume runs on `~/.claude`. D12 covers only the orch, so nothing reconciles task resumes on `default`, and neither decision states the exception.

5. MEDIUM, design. D9 / D11 / D13 (:140, :165, :189). A row set by hand is a pin that wins over the chain, while a row an `auto` pick writes only records the pick. Today's `accountRow` holds only `Value` and `Account` (accountrow.go:17–24); a hand-set `auto` and a pick-written `auto` look identical. Rows that older launches wrote from the setting (`rowAtLaunch`, accountrow.go:50–52) hold numbered values. The record never says how a pin is told from a pick in the stored row, nor whether an older row reads as a pin. If old rows count as pins, they override D11's chain, so a changed entry `account` never reaches tasks with a worktree on this machine.

6. MEDIUM, design. D7 / D12 (:103, :110, :174–176). An orch whose stored launch line passes D12's usability check is left alone, so it keeps its pre-change status line with no `--kind` and no `--launch` (doc.go:116: a strand relaunched from its stored line keeps it). Resumed task sessions likewise keep their old line, since a resume line is never rebuilt (doc.go:136). Under D7 such sessions never stamp the ledger. D8 then counts them as burning nothing and spreads their real burn over the launches it does see, with no bound or end stated.

7. MEDIUM, design. D8 internal, reaching D9 (:124–125, :135). The rule for an account with no rate ("admits a session while … fewer than 2") does not say whether it replaces or adds to the forecast check against the target. An account at 95% with no rate yet, such as right after the upgrade when the sample log starts empty, is admitted for two sessions. D9 then ranks it among the admitting accounts by its seven_day reset and can pick it first.

8. MEDIUM, consistency. Acceptance criterion for D8 (:246) against D8 (:121). Take the seven_day case: 50% used, 120 hours to reset, the same 8 points an hour, horizon capped at 5 hours. One run's forecast is 50 + 8×5 = 90%, over the 85% target, so D8 refuses even the first run. The criterion's "refuses nothing a five-hour projection keeps under the target" names no expected admit or refuse and no figure, so it pins nothing.

9. LOW, design. D9 / D10 (:137, :152). A reservation lapses after 10 minutes, but D9 has the first launch take the reservation's account "when it is still a candidate". Whether a launch that comes after the lapse still takes the lapsed reservation's account, or picks afresh, is unstated. In the first case the account was admitted but is no longer counted in any burn.

10. LOW, design. D11 / D13 (:165, :187). D13 freezes the tasks' inherited account into this place's task_account. From then on, an account change at a place above no longer reaches these tasks, which silently changes D11's inheritance for the subtree. D13's bound ("the tasks' accounts stay as they are") does not say this.

11. LOW, design. D7 / D8 (:108, :110, :118). A status line call without `--launch` records a reading. If that call also appends a sample, the sample has zero active launches, and D8's equal share of the rise among the later sample's active launches is undefined. The record does not say whether such a call appends a sample.

12. LOW, design. D7 / D8 (:108, :126). Samples are pruned at 24 hours, but claude.pacing.rate_span is a Machine key with no upper bound. A rate_span over 24 hours silently averages over fewer samples than it names.

13. LOW, design. D1 / D3 (:31, :63). A legacy number `n` reads as the n-th letter, and that letter then resolves through the machine's map. Where the map sends that letter elsewhere, as OSL46 maps `B` to 1, a legacy `2` lands on account 1. A number above 26 has no letter at all. D1 states neither case.

14. LOW, consistency. Constraint PATTERN-shuttle-provider-seam (:219) against D5 and D12 (:87, :174). The constraint names only dobby, batten and board as reaching account state through the account capability. D5 has `lym machine start` read the Claude registry, and D12 has `orchcli` read the account an orch launched under, which today is claudeengine's `account.json` (accountenv.go:16). Neither decision says these consumers go through the capability.

Tool calls: none. Every finding comes from the inherited context. I created no throwaway repository.
