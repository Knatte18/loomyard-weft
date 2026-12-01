```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked every pair of decisions that act on the same state, then checked the criteria and constraints against those decisions.

**Pairs checked**
- Added-after (hub registration) × D4 "A fixed number needs no listing": broken
- Added-after × D7 status line records "any positive number, listed or not": broken
- Added-after × D1 value validation at the board write: broken (D1 checks only the form of the value)
- Added-after × D5 worktree-creation resolution: broken (D5 checks only the directory and login)
- Added-after × D10 `set` with a number: broken (D10 checks only the directory)
- Added-after × D4 transcript search over every `~/.claude-account<n>` on disk: broken (it reaches unregistered accounts' directories)
- Added-after × D8 candidate pool from the listed numbers: held
- D5 × D6 (task rows written at creation, prime and beam rows rewritten per launch): held
- D5 later-launch fill × D7 "only a launch writes a row": held
- D6 × D10 (`set` refused in the prime and in a beam): held
- D6 `auto` keeps its account × D9 switch rewrites the account and keeps `auto`: held
- D9 fixed wait × orch watcher's own wait through `SwitchAccountOnLimit`: held
- D8 creation-time fallback × D6, D10 and the D5 launch fill picking `auto` when every candidate is passed over: broken (the record does not define the outcome)
- D2 × D3 (a task's `beam.account` comes from its entry alone, not its worktree files): held
- D1 × D2 beam refusal, and the done beam passed over: held
- D1 change notice and D5 row kept × D11 `--text` resolved value: broken
- D2 moved task × D5 row kept: held
- D4 old-shape refusal × D5 fill and D6 launches: held (acknowledged under Open risks)
- D4 pins retired × D6 replaces the beams pin: held
- D13 × D7 status-line naming: held
- D9 missing-row wait × D5 launch fill: held
- Criteria D4/D7 "unlisted" cases × Added-after: broken
- D9 criterion × D9 deadline and stop bounds: broken (not pinned)
- Constraint `PATTERN-refusal-way-forward` × the Added-after refusals: broken (they are not covered)

**Findings**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D4, D1, D5, D7, D10 and Acceptance criteria.
   - Summary: the parent's "Accounts are registered per hub" entry is not folded in.
     - D4 says "A fixed number needs no listing".
     - D7 records status-line readings "listed or not".
     - D1, D5 and D10 accept any number whose directory holds a login, so an entry or `set` naming account 2 on a hub that registers only 1 runs under account 2.
     - D4's transcript search reads every `~/.claude-account<n>` on disk.
     - The criteria for D4 and D7 assert the "unlisted 3" cases.
     - No criterion or constraint covers the board-write refusal or the worktree-creation refusal.
   - Evidence: decision-record.md:114, :165, :119, :54-55, :134, :209, :255, :291, :295, :265.

2. **MEDIUM, design.** Location: decision-record.md D8, with D6, D10 and the D5 fill.
   - Summary: D8's fallback to the earliest block end applies only "At worktree creation". A pick at a launch (D6 on the prime or a beam with no `auto` row, D5's launch fill) or at D10 `set auto` with every candidate passed over has no stated outcome.
   - Risk: it could fall under "no candidate at all … resolution stops", which would refuse an orch launch while every account is limited. That contradicts D9's rule that `auto` waits when no candidate is left.
   - Evidence: decision-record.md:133, :148, :181-182, :192, :210.

3. **MEDIUM, design.** Location: decision-record.md D11 against D1 and D5.
   - Summary: `--text` shows the value D2's lookup resolves. A fixed entry changed after Worktree-Create keeps its old row (D1 notice, D5), so `--text` shows the new number while the run still runs under the old one. The record gives the true account only for `auto` rows.
   - Consequence: this misses the purpose of seeing which account a run uses.
   - Evidence: decision-record.md:60-61, :131, :223-224, :226.

4. **LOW, consistency.** Location: decision-record.md Acceptance criteria D9 (line 298).
   - Summary: no criterion pins D9's stated bounds: the run deadline not ending the wait, and a stop or pause still ending it.
   - Evidence: decision-record.md:196-197, :298.

Tool calls: none.
