# Support log — a board entry names the Claude account its run uses

## Interview

### Turn 1 — the board and the code

The session ran autonomously; no operator answered in the pane.
The entry's Operator decision section settled the values, the hard rule for fixed accounts, the numbering and the project-chain inheritance.
No `Decision for board-entry-claude-account:` note was on the board.
The note `account-quota-in-overview` waits on this task and owns the quota display, so it stays out of scope.

Three explore subagents read the account code, the per-task setting chain and the board's entry model.
Facts the design rests on:

- `claude.accounts` and `claude.account_pins` are machine-layer keys of `claudeengine`; the machine layer is never reconciled, and `configengine.ValidateMachine` refuses a retired key or a changed shape with "remove it from the machine override".
- A project entry carries no `run_settings` or `profile` today; `boardengine.Task.validate` refuses them.
- The root, P0, is no stored entry; its value is the prime's.
- `hubgeom.TaskSettingChain` walks `hubgeom.ParentOf`, the origin record first and the board's `ParentBeam` as fallback.
- A fixed account's wait at a usage limit is the existing path that runs when `SwitchAccountOnLimit` reports false.

### Turn 2 — design picks

Every pick in the question ledger was made by this session, as auto-picks.

### Turn 3 — operator decision through `ly:orch` (creel #4300)

The orch relayed an operator decision in scope: the status bar's account part becomes `account2: [5h: 1%] [7d: 0%]`, `default` shown the same way.
Recorded as D13; the line is the one `Claude.RecordStatusLine` returns.
Answered with creel #4301.

### Turn 4 — operator decision through `ly:orch` (creel #4302)

The orch relayed an operator decision in scope: `auto` weighs every window an account's plan has, never the seven-day window alone.
Recorded in D8, with a criterion pinning account 2 at a high five-hour window losing to account 1 with no five-hour window.
Answered with creel #4303.

### Turn 5 — lens review

Six forks returned reports; none was missing. Findings, merged across lenses:

- bound-breaker 1 (BLOCKING), a run on a fixed account never waits for the reset: fixed. Checked `internal/shuttleengine/apierrorretry.go` and `accountrelaunch.go`: a false switch is re-sent as an API error and ends the run. D9 now adds a bounded wait in the run.
- walkthrough 1, existing-paths 1, bound-breaker 2, the claude engine cannot reach the lookup and resume probes would write rows: fixed in D7. `hubgeom.EngineWorktree` hands the value in, and only a launch writes or picks.
- walkthrough 2, bound-breaker 6, the row type change breaks old files and older builds: fixed in D5 with the new `rows` key.
- walkthrough 7, a bare-number old name read as a number: fixed by the same new key.
- walkthrough 3 and interactions 5, the README column depends on the machine: fixed in D11. The README shows own values only, and `--text` shows resolved values.
- interactions 1, walkthrough 4, bound-breaker 3, existing-paths 5, a task's local `beam.account` is dead or wiped: fixed in D2 and D3. A task's `beam.account` is read from its entry alone, and a criterion pins it.
- interactions 2, walkthrough 6, existing-paths 3, bound-breaker 8, the status line refuses unlisted accounts: fixed in D7.
- existing-paths 2, transcript search misses unlisted directories: fixed in D4.
- interactions 3, `set` can move a fixed row from any agent: fixed in D10 with the strand-slug refusal.
- interactions 4 and bound-breaker 4, a done beam and a project made a beam: fixed in D1 and D2.
- interactions 6 and leanness 2, the board-read bound is stated twice: fixed by cutting the Constraints bullet.
- interactions 7, an old session's switch: fixed in D9. A missing row waits.
- walkthrough 5, the notice misses Worktree-Create: fixed in D1, "at or past".
- existing-paths 4, the replay field table: fixed in D1 and a criterion.
- existing-paths note, the transcript copy on an operator move: fixed in D10.
- existing-paths D5 note, a pair rebuild keeps an `auto` row: fixed in D5.
- bound-breaker 5, the `--unset` way forward is unproven: fixed in D4. `configengine.Unset` rewrites with no load (`internal/configengine/set.go`), and the claude engine names it in its own message.
- bound-breaker 7, "no other path" was too wide: fixed in D9, which names the two operator paths.
- bound-breaker 9, promote skips the caller check: fixed in D1.
- board-scope 1, notes not addressed: fixed in D1, which lets notes carry `account` and keeps it on promotion.
- board-scope 2 (`decision`), the cut-over refusal: kept under Open risks for the parent, unchanged.
- leanness 1, 3, 5, 7, 8 and 9: fixed. The assumptions are trimmed, the leaf-packages constraint is cut, the Out bullet is cut, the `get` sentence is cut, the glossary line is fenced, and open risk 2 moved into D2.
- leanness 4: fixed by replacing D1's tolerant-record sentence with the replay clause.
- leanness 6: fixed. D13's rationale keeps only the creel id.

## Rejected alternatives

- Holding `account` in an entry's `run_settings` as `beam.account`, with no top-level field:
  one place for every per-task key, but the operator chose a field set like `profile`, with `promote` taking it.
- Allowing both the field and `run_settings` `beam.account` on one entry: two places for one value, so the lookup would need a precedence rule nobody asked for.
- Re-resolving a task worktree's account at every launch: it would honour a later entry change at once,
  but `auto` is ruled to choose at spawn, and a change mid-run moves a running task's transcript between accounts; the notice and `lym claude account set` cover the change.
- Rewriting the old `claude.accounts` machine file automatically: the config-layer rules forbid any reconcile from touching the machine file.
- Keeping `claude.account_pins` beside the board value: the operator ruled the project's value replaces the beams pin.
- Keeping the weights as a tie-break in `auto`: the operator ruled no fixed weights.
- Changing `worktrees` in the account file to a struct row: an older build and an old file would fail to decode, so the rows take a new key.
- Letting `claudeengine` read the board for D5 and D6: `hubgeom` imports `claudeengine`, so the import would cycle, and the provider seam forbids it.
- Letting a fixed account's run end as an API error and leaving the restart to the orch: the operator ruled that the run waits for the reset.
- Keeping `hubgeom.ParentOf` as the chain and adding plain projects beside it: two walks over one inheritance, against the operator's "one mechanism".

## Review rounds

### Round 1

The review returned BLOCKING with seventeen findings; every one but the `decision` finding F16 was fixed in the decision record.

- F1: the added entry "Accounts are registered per hub" is folded in. D4 makes the listed numbers the hub's registered accounts; D1, D5, D10 refuse an unregistered number; D7 and D4's transcript search cover listed numbers only.
- F2: D4's refusal names only the retired keys the file holds, since `Unset` refuses a missing key.
- F3, F4: D9's wait caps itself at seven days after the limit and covers the skill-load turn too.
- F5, F11: D1, D9 and D10 state the strand-name check's bound and who drives a fixed row's change.
- F6: a beam absent on this machine stops `beam.account`'s resolution.
- F7, F12: D5 names the teardown as the row's drop, a new worktree's fresh row, and the older build's refusal of the new machine shape.
- F8: D8's earliest-block-end rule covers every pick but the switch.
- F9, F10, F13, F14, F15, F17: criteria, D11's `--text`, D4's old `CLAUDE_CONFIG_DIR` search, D7's old `account.json` names, D10's route and D5's darwin pin.
- F16 (`decision`): Q11 stays open for the parent.

### Round 2

The review returned BLOCKING with three findings, all fixed in the decision record.

- F1: the parent's added entry "Old account keys read as absent with a warning" is folded in. The new map takes the key `registered_accounts`, and the old `accounts` and `account_pins` become retired machine keys that read as absent with a warning. Q11 is resolved.
- F2: every launch checks its row's account against the hub's list; a fixed row on a dropped number is refused, and an `auto` row re-picks (D5, D6).
- F3: a caller that bounds a run by its own deadline extends it by the usage-limit wait (D9).

## Question ledger

- Q1 (resolved, auto-pick): where an entry holds its account. Pick: top-level `account` field on tasks and plain projects; `run_settings` refuses `beam.account`. Why: the operator's field decision and one place per entry.
- Q2 (resolved, auto-pick): where P0's and a beam's value live. Pick: `beam.account` in the prime's and the beam's `beam.yaml`, a per-task key with template `default`. Why: P0 has no entry, and the operator kept worktree-held values in `beam.yaml`.
- Q3 (resolved, auto-pick): when a task worktree resolves. Pick: once at creation, with a fill at the next launch for a worktree with no row. Why: `auto` chooses at spawn; worktrees made before the change need a row.
- Q4 (resolved, auto-pick): when the prime and beams resolve. Pick: at each orch or beam launch; an `auto` row keeps its account while the hub lists it. Why: orch sessions outlive many setting changes.
- Q5 (resolved, auto-pick): the new shape of `claude.accounts`. Pick: a map from number to `windows` under the new key `registered_accounts`, listing `auto`'s pool; the old keys are retired and read as absent with a warning. Why: the Idea keeps only windows per number, and the machine layer allows no automatic rewrite.
- Q6 (resolved, auto-pick): the `auto` measure of quota left. Pick: lowest highest-window use over unexpired readings, thresholds still pass an account over, tie to the lower number. Why: the operator's "most quota left" with no weights.
- Q7 (resolved, auto-pick): `lym claude account set` in the prime or a beam. Pick: refused, naming `beam.account`. Why: D6 rewrites those rows at each launch.
- Q8 (resolved, auto-pick): a slug the board does not hold. Pick: today's `hubgeom.ParentOf` walk. Why: adopted worktrees may have no entry.
- Q9 (resolved, auto-pick): what the board column shows. Pick: the README shows own values only; `--text` shows the resolved value, marked when inherited, and a live `auto` account. Why: the committed README must not depend on which machine renders it.
- Q12 (resolved, auto-pick): how a fixed account waits in a run. Pick: the run holds the limited turn without counting it until the reset, then re-sends once. Why: today's API-error retry ends the run long before a reset.
- Q13 (resolved, auto-pick): whether notes carry `account`. Pick: yes, kept on promotion. Why: the entry says every entry carries it.
- Q14 (resolved, operator decision via `ly:orch`, creel #4302): which windows `auto` weighs. Answer: every window the plan has.
- Q10 (resolved, auto-pick): status line on `default`. Pick: yes, recording under `default`. Why: the note `account-quota-in-overview` shows `default` too.
- Q11 (resolved, parent's added entry "Old account keys read as absent with a warning"): whether the old machine-file keys refuse a Claude launch after the landing. Answer: no; they read as absent with a warning naming the `--unset` command (D4).
