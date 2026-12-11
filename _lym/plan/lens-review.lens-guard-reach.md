```yaml
lens: guard-reach
outcome: reported
```

Guard-reach lens: whether each guard, refusal or branch the cards add can be reached from a real entry point, and whether its guarded site comes back unguarded elsewhere.

**Findings**

1. **MEDIUM**, card 6 (autonomy-cells-resolver), D8 and D9: the resolver misses beams on a ParentOf chain.
   - Card 6 sets `Beam` only in `TaskSettingChainFromBoard`, but `parentOfChain` also builds chain places for a slug the board lacks. Each parent there is built as `TaskSettingPlace{Name, Anchor, Entry: head}`, with no `Beam`.
   - So on a ParentOf walk, a parent that is a beam never has its tracked file read for overrides.
   - A parent absent from this machine is dropped outright by `if present || head`, so it is never reported as an unread place.
   - A narrowing override in such a beam is therefore lost, which breaks D9's bound that one "in a beam absent from this machine, is never lost".
   - Evidence: `internal/hubgeom/tasksetting.go:90-108`. Card 6's Edit list names only `internal/hubgeom#TaskSettingChainFromBoard`.

2. **LOW**, card 7 (readers-carry-the-reading): the new unread-level branch of `RoundHeld` can never be reached.
   - Card 7's ImpactSummary says "`RoundHeld` now holds over an unread level", because `accept-held`'s unread verdict is `held`.
   - But `holdHeldRound` calls `Deps.HeldRound` (which reaches `RoundHeld` through `heldRoundReading`) only after `holdsAt` answers `lym`.
   - `holdsAt` asks `held-round-hold`, whose unread verdict is `none`. So an unread level never gets as far as `RoundHeld`, and no run is held that was not held before.
   - The claim names a behavior change that cannot occur.
   - Evidence: `internal/autonomyengine/held.go:88` (`if !stamped || !m.holdsAt(item.Slug)`) comes before `held.go:107-108` (`m.deps.HeldRound`); `held.go:143-145`.

3. **LOW**, card 5 (autonomy-cells-config), D8: the refusal fires on every load of the beam config, not only on a write.
   - Card 5 puts the `checkAutonomyCell` refusal in `LoadConfig`. That is the module's loader, not only the write check that `CheckLoad` runs after `--set`.
   - So a disallowed override hand-edited into the Bolt beam.yaml makes every load of the beam config that stacks the Bolt file fail.
   - D8 has the lookup read such a cell as unset with a warning. Card 6 does that for the resolver, but loads through `LoadConfig` stop instead.
   - Evidence: the per-task check loop in `internal/dobbyengine/config.go` (~:313, `for _, key := range TaskSettingKeys()` inside `LoadConfig`), which is the site card 5 extends.

4. **LOW**, card 11 (cells-write-guard), D8: the editor path writes the key with no guard.
   - Card 11 calls `refuseTaskStrandCellWrite` only before `setModule` on the `--set` and `--unset` paths.
   - `dispatch` goes on to the editor branch for a bare `lym config beam` at the worktree layer, which writes the whole file, `autonomy_cells` included, without the guard.
   - That path needs a terminal, so it is bounded, but the card's Intent does not name it as let through.
   - Evidence: `internal/configcli/configcli.go:546-556`, where the set and unset returns are followed by the print and edit dispatch.

**Calls made**

- `sed`/`grep` of `internal/hubgeom/tasksetting.go:85-112`, `configcli.go:850-880`, the `ValidateLocal` callers and the configcli write paths: my context lacked the body of `parentOfChain`, the body of `touchesBoardSetting`, and which writers bypass `dispatch`.
- `sed` of `configcli.go:515-560` and `writtenKeys`, plus a grep of `runMenu`: my context lacked how `dispatch` routes set, unset and edit.
- A grep of `circling.go` preRun and `autonomyengine` `holdsAt`: my context lacked whether the circling pre-run loads the beam config, and where `holdsAt` sits.
- A grep of `HeldRound`/`holdsAt` in `autonomyengine` and of `LoadConfig` in `circling.go`: my context lacked the order of `holdsAt` and `HeldRound`, and the module `circling.go` loads.
- A grep of the production readers of `.AwaitsOperator` outside shedadapters: my context lacked whether any other site uses the mark as a stand-in for the hard cap.
