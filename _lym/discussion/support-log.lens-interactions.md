```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's decisions that touch the same state, then checked the acceptance criteria and constraints against those decisions.

**Findings**

1. **BLOCKING — D2 × D5.** Moving `loom.discussion` across modules can lose the value: the prune of keys the template lacks can run before the move.
   - D5 treats a leftover `discussion:` block in `loom` as "any key the template lacks does today". For local files, PATTERN-config-layers says: "A local override file is pruned of every such key on any reconcile". `lym config reconcile --apply` also prunes such keys (`PruneUnknown`) from worktree and hub base files.
   - `configsync.ReconcileHubWideAt` and the worktree reconcile iterate `configreg.Modules()` sorted by name, and `loom` sorts before `motif`. So a reconcile prunes `discussion` from `loom.local.yaml` while handling `loom`. When the `motif` step runs its cross-module move, there is nothing left to move.
   - Most worktrees hold `discussion` bounces in `loom.local.yaml` today. D5's own way forward, `lym config reconcile --apply`, is the command that destroys the value.
   - D2 must state that the cross-module move runs before any prune of the old module's file, in every reconcile. The tapestry side does not have this problem, because `tapestry` is unregistered and never iterated or pruned.

2. **MEDIUM — D1 × D2.** The flat `discussion_*` old names have no stated owner.
   - D1 says the flat names "come with" `motif`. D2 says "the old module's own move table first". If loom's table drops them, the cross-module entry `loom.discussion` does not match a flat `loom.discussion_max_bounces`, so the key is stranded. If loom's table keeps them, `refuseMovedKeys` refuses loom loads in default and worktree layers, against D5's bound "never refuses".
   - Today it works only because `loom` sorts before `motif` in the module loop.
   - The record should name one owner. For example, loom keeps the flat names and its in-module move runs inside the cross-module pass. D5's bound should also cover the flat names.

3. **MEDIUM — D4 × `runprofile.ReinterpretJacquardBlocks`.** D4 can copy discussion settings into every profile's `jacquard` block.
   - `jacquardSettings` copies the `tapestry` recipe block and deletes only `loom.discussion`. Once D4 renames modules inside the block, the `tapestry` block holds a `motif` module, and the derivation copies `motif` into the `jacquard` block. D4's wording "now holding modules `motif` and `jacquard`" reads as approving that.
   - On a hub whose marker is not yet applied, the order of the walk's reinterpretation and `moveBlocks` decides what lands.
   - D4 should say the derivation drops `motif`, the new home of `loom.discussion`, and should hold for either order of reinterpretation and block move.

4. **LOW — D2 × D3 × the hub seed step.** The design is right only if the `tapestry` move and stub run inside the `jacquard` step, which the record implies but does not state.
   - The walk calls `ReconcileHubWideAt` with `SeedDefaults: true`. That seeds an absent per-worktree module's hub file from the prime's own file or the template, before or regardless of the cross-module move.
   - Since `tapestry` is no longer a module and is never iterated, D3's hub stub rewrite and D2's hub move must both happen in the `jacquard` step, after seeding.
   - One sentence in D2 or D3 would pin this.

**Pairs checked**

- D1 × D2 (flat old names, table ownership): broken, finding 2.
- D1 × D5 (old-name refusals in `refuseMovedKeys`): broken through the flat names, finding 2.
- D2 × D3 (move empties files, stub, second reconcile is a no-op): held.
- D2 × D5 (stray old path at load, then reconcile): broken by the prune ordering, finding 1.
- D2 × D4 (same table for files, `run_settings` and blocks): held.
- D3 × D5 (`lym config reconcile --apply` removes the stub and is the way forward): held for the stub, broken for `discussion` by finding 1.
- D3 × the version-skew constraint (an older build writes keys into the stub, a later reconcile moves them and the new path wins): held.
- D3 × hub seed (`SeedDefaults`): held only implicitly, finding 4.
- D4 × `ReinterpretJacquardBlocks`: broken, finding 3.
- D4 × D5 (the walk carries old names, writes refuse them): held.
- D5 × D6 (`CheckSettingKey` refusals, recipe yamls renamed): held.
- D6 × D7 (PATTERN text): held.
- D1 × Scope (`raddle`, `review` and `code` stay in `loom`): held.

**Criteria and constraints against the decisions**

- AC1 × D2, D3, D4: held. Its `loom.local.yaml` fixture would catch finding 1 at test time, but the decisions don't prescribe the order.
- AC2 × D5: held.
- AC3 × D5: held, but the local-layer refusal points to the command that prunes (finding 1).
- The constraint "no automatic removal of a key the running template lacks" × D3: held. The prune problem is in the existing prune, not in D3.
- The version-skew constraint × D3: held.

**Tool calls**

1. Read `jacquardSettings` in `internal/runprofile/reinterpret.go`. My context held only the head of `ReinterpretJacquardBlocks`, not what the derivation copies.
2. Read `ReconcileHubWideAt`'s seed rule in `internal/configsync/configsync.go` and the walk's `SeedDefaults` call. My context lacked the order of the module loop and how a per-worktree module's absent hub file is seeded.
