---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Commit f7c47a891 carries `Pattern-Departure: PATTERN-config-layers — the retired claude.accounts list lives in the machine layer, which the entry's own Machine layer rule bars every reconcile, hubreconcile.Ensure included, from reading, rewriting or removing, ...`. The entry's text forbids the headline way for this key: its Machine layer section says no reconcile, hubreconcile.Ensure included, reads, rewrites or removes `<module>.machine.yaml`, and its Config reinterpretation rule lets a reinterpretation rewrite only the hub base file. A move table applied by configsync on reconcile therefore cannot reach the machine file either. The trailer names a known entry that forbids the way, so the departure holds."
---

The focus directive asked whether a commit of `0cd956d9444d6983933d706920ef6331bbf3682a..HEAD` carries a `Pattern-Departure:` trailer naming `PATTERN-config-layers` for the migration in `internal/shuttleengine/claudeengine/accountmigrate.go`, and whether the entry's own text forbids the headline way.
`git log` over the range shows the trailer on `f7c47a891`, an empty commit added by the round-2 fixer.
Read against `pattern/PATTERN-config-layers.md`:

- The headline rule sends a meaning change through a `configreg.Reinterpretation` and a key move through a move table, both run by `hubreconcile`.
- The Machine layer section states that no reconcile, `hubreconcile.Ensure` included, reads, rewrites or removes the machine file, where `claude.accounts` and `claude.account_pins` live.
- The Config reinterpretation rule says a reinterpretation rewrites only the hub base file behind a once-per-hub marker.

So the headline way cannot reach the retired list, and the trailer's reason is one the entry's own text forbids.
The migration itself still uses only `configengine` to locate, read and write the layer (`configengine.Layers`, `LayerFile`, `Set`, `Unset`), which the entry's Layers rule requires.
Its lock sits beside the never-tracked machine file under `.lym/config/`, which the Tracked-file locks rule of `PATTERN-lym-files` does not govern.

F1 is resolved.
The changes file for this round is empty, since the fix touched no file, so no changed hunk admits a new finding.

## Rejected

- `_lym/landing/summary.md` still names `TestExpiringQuota_Text` under Tests, which commit `017a8adde` removed and no test file holds now. The description is not a changed file this round and the stale claim is not BLOCKING, so the incremental rule admits no finding; the round's fixer or Finalize may drop the line.
