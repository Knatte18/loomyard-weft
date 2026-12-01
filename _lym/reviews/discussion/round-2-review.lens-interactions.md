```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens. I check every pair of decisions in the discussion record that act on the same state.

**Pairs checked**
- D4 (old machine-file shape refused) × Added "Old account keys read as absent with a warning": **broken**.
- Constraints bullet 2 (machine layer: "D4's old shape is refused") × the same added entry: **broken**.
- D4 acceptance criterion (old shape "refused naming --unset") × the same added entry: **broken**.
- Open risks line 1 and Q11 × the same added entry: **broken**, because the added entry settles them.
- D5 (an older build refuses the new shape "as D4's refusal of the old shape does the other way") × the same added entry: **broken**, since it leans on D4's refusal.
- D5 and D10 way forward (register with `lym config claude --layer machine`) × the added entry, on a machine file that still holds the old list: **broken**.
- D1 owner-machine registration check × Added "Accounts are registered per hub" (write where known, creation at the latest): held.
- D4 registered set = listed numbers × D7 status-line recording (default plus listed) × Added "Every session shows the account line": held.
- D2 stop for a beam absent on this machine (`beam.account`) × D6 beam launch, which always runs on the beam's machine: held.
- D2 stop × D11 `--text` and D7's read-only engine build, which show the value as unresolved: held.
- D2 first place (a task's worktree files, not for `beam.account`) × D3 (a task's local `beam.yaml` does not change its value): held.
- D5 row at creation × D6 rewrite per launch, which runs only in the prime and beams: held.
- D5 launch fill for a missing row × D7 "only a launch writes a row": held.
- D5 launch fill × D9 "missing row waits", which only applies to an old session's switch: held.
- D5 rebuild keeps its row, and a new worktree gets a fresh one × D10 `set`: held.
- D5 fresh row over the slug's stale row × D9 "a fixed row changes only through D6 and D10": held. This is a new worktree, not a change to an existing worktree's row.
- D6 `auto` keeps the row's account × D9 switch rewrites the account and keeps `auto`: held.
- D7 old `account.json` name read as none × D9 switch (fixed waits, `auto` excludes the row's account): held.
- D8 earliest-block-end for every pick but the switch × D9 switch excludes the launched account and waits: held.
- D8 "no candidate at all stops resolution" × D6 prime launch on the template `default`: held. An `auto` P0 with no listed account stops by design.
- D9 fixed-account wait × D10 "`set` takes effect at the next launch": **broken (LOW)**.
- D1 Worktree-Create notice naming `set` × D10 refusing an agent's strand: held, because the notice goes to the writer (operator or orch).
- D1 refusing `account` on a beam project, and refusing beam-flagging a project that holds it × D11 README beam column from `beam.yaml`: held.
- D2 one board read per chain × D7 `EngineWorktree` fill per engine build: held.
- D13 line format × Added "Every session shows the account line" (`default: [5h…] [7d…]`): held.

**Findings**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md:109`.
   - **Summary:** D4 still says a machine file that holds the old `accounts` list or `account_pins` "is refused by the claude engine's own load check". The parent's added entry "Old account keys read as absent with a warning" rules that such a file never refuses a launch. The record contradicts that ruling in several places:
     - D4.
     - Constraints bullet 2 ("D4's old shape is refused with a way forward", line 291).
     - D5's older-build sentence (line 126).
     - The D4 acceptance criterion (line 320), which pins the refusal.
   - **The mechanism is also missing.** The old file is refused inside `configengine` before the claude engine sees it:
     - `readLayers` runs `ValidateMachine` on the machine layer (`internal/configengine/layers.go:511-517`).
     - That check refuses a list where the template holds a map (`layers.go:367-369`) and refuses `account_pins` once the template drops it (`layers.go:363-366`).
     - `RetiredKeys` admits a retired path with no shape check (`layers.go:357-362`, `retiredCovering` at `:211`). It cannot cover `accounts`, which stays a live key with a new shape.
     - So "the claude engine reads those keys as absent" needs a `configengine`-level decision the record never makes.
   - **D5 and D10 way forward fails.** Their way forward, registering with `lym config claude --layer machine`, runs `ValidateMachine` on the merged document through `setEntries` → `validateOverride` (`internal/configengine/set.go:151-177`). While the old list is still in the file, the merged document fails. The way forward does not work until the operator runs `--unset`.
   - **Fix:** Fold the added entry into D4. State:
     - how `configengine`'s machine-layer check admits an old-shape `accounts` and `account_pins`, for example a shape exemption the claude spec declares;
     - that the claude engine reads them as absent and logs the warning naming `--unset` with only the keys the file holds.

     Then:
     - Rewrite Constraints bullet 2, the D5 older-build sentence and the D4 criterion. The criterion should pin a launch that proceeds and the warning text.
     - Make the D5 and D10 registration way forward name the `--unset` first when the file still holds old keys.

2. **MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md:306-309`.
   - **Summary:** The Open risks line ("refuses every Claude launch until the operator runs D4's `--unset`") and the support log's open Q11 (`_lym/discussion/support-log.md:112`) are settled by the added entry "Old account keys read as absent with a warning", which says it settles F16.
   - **Fix:** Drop the Open risks line. Mark Q11 resolved by the parent's added entry.
   - Under the incremental-round rule, the handler may want to fold this into carried F16 or into finding 1.

3. **LOW, design.** Location: `_lym/discussion/decision-record.md:210-212` (D9) against `:229` (D10).
   - **Summary:**
     - D10's rationale makes `set` the operator's one move for an existing task worktree, and a running session takes the new account only at its next launch.
     - D9's wait on a fixed row ends by re-sending the turn in the same session, with no relaunch.
     - So a `set` made during the wait does not move the waiting run until its reset, up to seven days.
     - The record does not say that the operator must stop the run, or that the wait re-checks the row.
   - **Evidence:** D9 decision text (`decision-record.md:199-207`, re-send once after reset); D10 (`:229`).
   - **Fix:** In D9, state that the wait re-reads the row on each wake and relaunches under a changed row; or state that a `set` during a wait takes effect only after a stop and restart of the run.

**Tool calls:** none. Everything came from the inherited context.
