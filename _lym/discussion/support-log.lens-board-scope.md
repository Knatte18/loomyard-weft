```yaml
lens: board-scope
outcome: reported
```

Task: board-scope lens review of the recipe-config-by-recipe decision record against the board.

**Findings**

- LOW (consistency), `## Open risks`, third bullet: the `lean-jacquard` line is not a board conflict.
  That note only says plan-ahead lives in jacquard's config at `internal/loomengine/tapestry.yaml`, and D1 keeps `plan_ahead` in `jacquard`, so the two agree. A stale path in a note's text is no risk to this run. Drop the line, or keep it as a plain observation.
- No BLOCKING or MEDIUM finding. The `config-version-skew` ordering question is a call for the parent, and the record already routes it there through `## Open risks`. So it needs no `decision` finding from this lens.

**Goal points of the entry**

- `tapestry.yaml` becomes `jacquard.yaml` with its keys unchanged under the new module name: met (D1).
- `loom.discussion` becomes `motif` config: met (D1). The record files it as `motif.discussion.*`, and the entry body does not settle that shape. It is an auto-pick, not a contradiction.
- Tapestry gets no config of its own and runs motif's settings, then jacquard's: met (Goal, D1, D6).
- Old settings in `_bolt`, every worktree's weft, and the local and machine layers: met (D2, D3). The machine layer is excluded with a reason: neither module has a `CategoryMachine` key.
- `profiles.yaml` nesting per recipe: met (D4).
- Board `run_settings` holding `tapestry.implementer`, and `_bolt`'s `loom.discussion.reviewer_fan`: met (D4, D2).
- Cross-module machinery in hubreconcile, configsync, profiles and run_settings: met (D2, D4).
- Do not refuse the old names in a way that stops every lym: met (D5 has a bound).
- Touches the same config loading as `config-version-skew`: acknowledged in `## Open risks`, ordering left to the parent.

**Entries, peers and parent commits checked**

- `config-version-skew` (T7): no conflict.
  - D3's stub and the Constraints leave general skew to T7.
  - Both change `PATTERN-config-layers` (T7 widens the reinterpretation rule, this task adds the cross-module move), but that is a text-only overlap of one PATTERN entry.
  - Ordering is routed to the parent.
- `lean-jacquard` (E7): no conflict. It wants a jacquard profile to turn plan review off and set the planner model. That is still expressible under `jacquard.plan.*`, which D4 keeps in the profile blocks.
- `account-walk-letters` (T32) and `account-letters` (T20): no conflict. They add `hubreconcile` walk renames for account values in `beam.yaml` and the board, a different module and keys; only the package overlaps.
- Peers from `lym loom peers`: `board-project-members`, `fabric-git-reads-typed`, `implementer-batch-progress`, `budget-only-verdict-sites`, `darn-red-gate-rate` and `account-registry`. None touches configreg, configsync, hubreconcile, runprofile or the loom templates, so none conflicts.
- Parent commits: `lym loom peers` lists none.

**Decision notes**

- No `Decision for recipe-config-by-recipe:` note appears in `lym board list`. None could be read, and none was unreachable.

**Further tool calls**

- None. My context already held the board list, this task's entry, `lym loom peers`, and the `config-version-skew` and `lean-jacquard` entries.
