```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision's mechanism run on one concrete case, checking the end state against the decision's stated purpose.

**Decisions walked**
- D1 — case: the prime's beam.yaml holds `2` and the hub list is `[A]`. The value reads as `B` and the walk renames it, but the "same commit" step breaks: the beam.yaml rename commits in the prime's worktree, while the letter list is in the hub's tracked claude config. **Broken** (finding 3).
- D1 with D3 — case: Neve's main hub, today on `default`/`auto` with accounts 1 and 2 registered, and no setting naming `2`. After the upgrade the list is `[A]`, so `auto` reaches only account 1. **Purpose missed** (finding 1).
- D2 — case: a machine with `~/.claude-account1`, `2` and `3`, where only 1 and 2 are registered in claude.registered_accounts. The seed also registers 3. **Purpose met in part** (finding 5).
- D3 — case: OSL46 maps `A` and `B` to 1, Neve maps them by position. Resolution holds. **Met.**
- D4 — case: `lym claude login B` on account 2 with no login. It resolves through D3, exports the directory and skips the login check. **Met.**
- D5 — case: register 3 writes `lym-account-3`, then machine start runs. `Desktop.Shortnames` matches only `lym-hub-`, so hub reconcile leaves account launchers alone. **Met.**
- D6 — case: hub X records a reading and hub Y's usage-limit switch records a block. Both land in the machine store, and the upgrade seed reads every hub's per-hub record. **Met.**
- D7 — case: a producer launch on account 2 whose first status-line call comes at session start, before any tool call. The stamp file does not exist yet, so the launch has no last activity and is not active. **Broken** (finding 2).
- D8 — case: the criterion figures (50%, 4h, 8 points/h → 82, then 114; seven_day → 60, then 70; 16 points over 2 launch-hours → 8; 20 minutes with no rise → 3; cold account → 2 admitted, 3rd refused). The arithmetic holds. **Met.**
- D9 — case: an `auto` task whose first launch holds an open reservation, then a usage-limit relaunch. The order and exclusion hold. **Met**, except for the candidate set at the upgrade (finding 1).
- D10 — case: dobby admits and writes reservation R (id, account, kind, model), then the run starts through dobby → batten pass → loom driver → shuttle launch. No step hands R's id to the launch, and R records no hub, slug or run to find it by. **Broken** (findings 2 and 4).
- D11 — case: P0 sets `account: A, task_account: B`, P1 sets nothing, task T under P1. T resolves to B and P1's orch to A. With P1 `account: C`, T resolves to C. **Met.**
- D12 — case: the prime's orch was rebuilt from a stored line with no account.json. The check fails and the orch relaunches with a resume. **Met.**
- D13 — case: the orch runs `set B` in the prime. It writes task_account from the old resolution, writes beam.account, and a detached child relaunches. **Met.**
- D14 — case: an `auto` task whose row's pick record says B renders `auto → B`. **Met.**
- D15 — case: account 2 has no five_hour reading. It shows as absent. **Met.**

**Findings**

1. **BLOCKING, design** — `_lym/discussion/decision-record.md:68` (D3), with D1:39–41 and D9:166.
   - Summary: at the upgrade, every hub that runs `auto` collapses onto account 1, which defeats the goal of spreading sessions over the accounts.
   - Why: claude.account_letters defaults to `[A]`. D9 takes its candidates only from the hub's letters. The D1 walk adds only the letters it writes for a legacy number. A `default` → `auto` rename, or an existing `auto`, adds none.
   - Concrete case: Neve's hub, whose `auto` spread over 1 and 2 according to the board entry, picks only account 1 after the upgrade. Nothing warns, and every session piles onto one account.
   - The walk cannot seed the list from the machine file, since no reconcile reads one (PATTERN-config-layers "Machine layer").
   - Fix: state the upgrade path for the letter list, such as the hub orch or operator adding letters, prompted by a warning. D15's overview and `lym claude account show` name each registered account no letter of this hub maps to, with the command that adds one. Add the case to D3's criteria.
   - Evidence: `decision-record.md:68`, `:39-41` and `:166`; board entry, "With `beam.account: auto`, no account had headroom".

2. **MEDIUM, design** — `_lym/discussion/decision-record.md:194` (D10), with D7:130–131.
   - Summary: the first status-line call removes the reservation before the launch can count as active, which reopens the gap F6 closed.
   - Why: the activity stamp exists only once a PostToolUse, PreCompact or PostCompact hook touches it. At session start the new run directory has none, so the launch has no last activity and is not active. Removing the reservation then leaves the account carrying neither, until the first tool call. A dobby pass in that window over-admits.
   - Fix: state that a launch counts as active from its first status-line call, with that call's time as its last activity when no stamp exists yet. Or remove the reservation only once the launch counts as active.
   - Evidence: `decision-record.md:194`, `:130-131`; `internal/shuttleengine/claudeengine/settings.go:483-487` (stamp written only by the hook's `touch`); `internal/shuttleengine/activity.go:237` (an absent stamp is skipped).

3. **MEDIUM, consistency** — `_lym/discussion/decision-record.md:41` (D1).
   - Summary: "a letter it writes that the hub's letter list lacks is added to that list in the same commit" cannot hold for the beam.yaml rename.
   - Why: that rename commits in the walked worktree, as the step does today ("committed with that worktree's reconcile"). claude.account_letters sits in the hub's tracked default claude config, a different checkout.
   - Concrete case: a worktree commit that holds `C` while the list add lags or fails makes D3 refuse the value as an unlisted letter.
   - Fix: state the order. The hub's list is committed first, and a worktree's rename to a letter waits until the list holds it.
   - Evidence: `decision-record.md:39-41` and `:72`; `internal/hubreconcile/walk.go:406` (`RenameWorktreeValues` runs per worktree); `internal/dobbyengine/reinterpret.go:306-331` (writes the worktree file).

4. **MEDIUM, design** — `_lym/discussion/decision-record.md:193-194` (D10).
   - Summary: "Its id reaches the run's first launch" names no carrier, and the reservation records nothing a launch could find it by.
   - Why: dobby's admission and the first launch run in different processes, separated by the batten pass and the loom driver. The reservation holds only its id, account, kind and model: no hub, slug or run. A launch therefore cannot look it up, nor tell that it is the run's first.
   - Fix: name where the id travels, such as a record in the run's worktree that the first launch reads and consumes. Or record the hub and slug on the reservation, and say how a launch knows it is the run's first.
   - Evidence: `decision-record.md:191-195`.

5. **LOW, design** — `_lym/discussion/decision-record.md:56` (D2).
   - Summary: the one-time seed from the directories present registers accounts the operator had left unregistered.
   - Concrete case: `~/.claude-account3` exists, but no hub's claude.registered_accounts lists 3. After the upgrade, 3 joins `auto`'s candidates whenever it holds a login.
   - Fix: seed from the numbers the hubs' machine files register under the retired key, falling back to the directories only when none does. Or state the widening as accepted.
   - Evidence: `decision-record.md:56-58`; `internal/shuttleengine/claudeengine/accountconfig.go:78-89` (today's registration is the key, not the directories).

6. **LOW, design** — `_lym/discussion/decision-record.md:131` (D7).
   - Summary: a launch whose session has ended still counts as active for up to the 10-minute active span. It takes shares of rises and adds its rate to the burn, overstating the forecast and holding starts after runs end.
   - Fix: drop a launch's ledger entry, or mark it ended, when its run stops or its strand is gone. Or state the overstatement as a bound.
   - Evidence: `decision-record.md:128-132`.

Tool calls:
1. Grep for `ActivityStampFileName` and a read of `settings.go:480-495`: the manifest did not show who creates the activity stamp, which finding 2 needed.

No throwaway repositories were created.
