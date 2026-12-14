```yaml
lens: guard-reach
outcome: reported
```

## Guard-reach findings

Four findings: one BLOCKING, two MEDIUM, two LOW. Three guards are reachable only in part. One new site has no guard: a second action on an item whose child still runs.

**Per guard, reachable or not**

- **Card 1**
  - `Remove` on a file already gone: reachable, since `List` prunes first (`runproc/record.go:238-239`).
- **Card 3**
  - The no-write on the level already set: reachable.
  - The local-override refusal: reachable.
  - `autonomySetCmd`'s refusal for a directory that is no lym worktree: reachable.
  - `started` skipped when nil: reachable, since beamcli passes nil.
- **Card 4**
  - The refusal of a value the key does not take: reachable.
  - Skipping a place that is `Absent`, or whose `Name` is empty: not reachable from the only caller (card 9), which hands head places of local beams and board tasks. A local beam's head is never marked `Absent`, and no head is the prime's place (`dobbyengine/tasksetting.go:41-63`).
- **Card 5**
  - `found` false when no tip is fetched: reachable.
- **Card 6**
  - The view-action wait on a move of the prime or a beam: reachable.
  - A failed read ending the verb through `fail`: reachable.
  - A plain pair never waits: correct, since `dobbyWorktrees` returns nil for it (`anchor.go:370-383`).
  - `EndDobbies` has one call site (`anchor.go:469`), so the ending the wait guards recurs nowhere else.
- **Card 7, `checkAction`**
  - Unknown action name: reachable through the `{action}` path segment.
  - Slug with no item of the action's kind: reachable.
  - `ask` that is no open ask: reachable, but an open ask that is not the latest passes and then always meets the verb's refusal (finding 3).
  - Task worktree not on this machine: reachable for an A1 halt with no local pair.
    - Not reachable for `answer` or `pr-continue`: their items exist only when `pairOf` finds the pair (`viewcli/runs.go:96-99`).
  - Empty free text: reachable.
- **Card 7, server**
  - `serveEnd` for an item with no running child: reachable from a page not yet refreshed.
  - `begin` refusing with 409 while closing: reachable.
  - `check` on idle, replaced and stopped: reachable.
  - `check` answering exit while closing with neither replaced, idle nor stopped: reachable, with no branch to take (finding 4).
  - A second action on an item whose child runs: no server guard exists (finding 1).
- **Card 8**
  - A level outside `stopclass.Levels()`: reachable from a form posted by hand.
  - `serveAutonomy`'s 409 while closing: reachable.
  - `tenting` value check: reachable.
  - A second autonomy POST while the first write's child hangs: no guard (finding 1).
- **Card 9**
  - Throttle machine not among `FarmMachinesOfHub`'s names: reachable.
  - Duration outside `throttleDurations`: reachable.
  - `farm` and `placement` value checks: reachable.
- **Card 10**
  - Owner refusal in `checkAction`: reachable for actions on halt items (`resume`, `cancel`, `decision`).
  - Not reachable for `answer` or `pr-continue`: a run owned elsewhere has no ask or pull-request item, so the "no item" refusal answers first (finding 2).
- **Card 11**
  - Dev-mode refusal of every POST but `/hubs`: reachable.
  - `awaitActionsAndEnd`'s refusal at the cap: reachable for a named session.
  - Restart when the running server's `DevDir` differs: reachable.
  - `setHanded`'s dev mark: reachable.
  - Dropping dev-marked paths at start: also fires on a dev-mode re-exec and a fresh dev serve, an unguarded recurrence (finding 3, second item).

**Findings**

1. **BLOCKING, design, card 7 (`checkAction` / `Server.runAction`), with cards 8 and 9.** "Actions disabled while the item's child runs" holds only on the rendered page.
   - Nothing on the server refuses a second POST for an item or switch whose flight still runs. A stale form, a double click or a form posted by hand starts a second child.
   - That child replaces the item's `flight`, which card 7 says lasts "until another action on that item replaces it". The first child then has no end action, since `/end` is keyed by item. It holds the re-exec and idle exit until `runproc` ends it.
   - The same gap exists for a second autonomy POST in card 8.
   - Evidence: card 7, Intent, "An item's `flight` … stays on the server, keyed by the item's kind, slug and ask, until another action on that item replaces it"; card 7's `checkAction` list holds no running-flight check.
   - Fix: `checkAction` (and `serveAutonomy`) refuse with 422 while the item's flight runs, naming the end action.

2. **MEDIUM, consistency, card 10 (`checkAction`).** "every action of such a run meets the owner's refusal" is false for `answer` and `pr-continue`.
   - The same card stops reading asks and pull requests for a run owned elsewhere. Card 7's earlier "no <kind> item" check then answers first.
   - Evidence: card 10, bullets "the parent asks, the pull request and the asking sessions … are not read for such a run" and "ahead of the task worktree check, so every action of such a run meets the owner's refusal".
   - Fix: narrow the claim to the halt actions, or place the owner check before the item lookup, keyed on the run's records.

3. **MEDIUM, consistency, card 7 (the `answer` ask check) and card 11 (`startingState`).** Two guards sit where their state does not match the state they protect.
   - **Card 7.** `checkAction` admits any open ask, but the verb answers only the run's latest ask. Every answer form on an older open ask passes the check and is always refused by the verb. Card 7's own tier1 test relies on this.
     - Evidence: `loomcli/parentreview.go:346`, help text "It answers only the run's latest ask"; `viewcli/runs.go:189-193`, which lists every ask not ended.
   - **Card 11.** The drop of dev-marked paths, which D15 scopes to "a serve without --dev", stays unconditional in `startingState`. A dev-mode server's re-exec and a fresh dev serve also drop the hubs it took through `/hubs`.
     - Evidence: `hubview/run.go:200-203` (`if hub.Dev { continue }`, no mode test); card 11 says "a serve without `--dev` drops every such path at start, as `startingState` does now".
   - Fix: check the ask against the run's latest open ask. Condition the drop on `Options.DevDir` being empty.

4. **LOW, design, card 7 (`watchServer` / `lifecycle.check`).** Once `Replaced` has marked the server closing, the binary can go back to its start identity, or `CheckWith`'s fresh stat can see no change twice.
   - `check` then answers exit with neither a replaced nor an idle cause. The card names no exit for that case, so the server stays closing, answers 409 to every action, and never exits.
   - Evidence: `selfexec/selfexec.go:84-86` (`CheckWith` returns without exec when `changedTwice` is false); card 7, "calls `CheckBinary` … only once `check` answers exit on a replaced binary, and returns `exitIdle` only once it answers exit on an idle one".
   - Fix: name the exit for that case, such as `exitReplaced`.

5. **LOW, design, card 4 (`GateHostOverrides`).** The `Absent` and empty-`Name` branches guard states the only caller never hands in.
   - Evidence: card 9, "over the head place of `hubgeom.TaskSettingChain(prime, slug)` for each local beam and each board task"; `dobbyengine/tasksetting.go:57-59` (`Absent` marks a beam not on this machine).
   - Fix: drop the branches, or state the caller that hands such places.

**Tool calls**

- `grep` of `EndDobbies(`, `passesInFlight(` and any recover path in `internal/fabriccli`: to confirm whether the anchor ends dobbies at another site card 6's wait does not guard. The manifest showed only `moveAnchor`'s call.

No throwaway repository was created.
