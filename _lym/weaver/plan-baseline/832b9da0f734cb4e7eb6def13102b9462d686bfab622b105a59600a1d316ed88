# Card 8 — configcli-old-names

**Create:**
- `plan:internal/configcli#refuseMovedAwayEdit` -> `func refuseMovedAwayEdit(spec configengine.Spec, saved []byte) error`

**Edit:**
- `internal/configcli#Command`
- `internal/configcli#setChecked`
- `internal/configcli#checkHubModule`
- `internal/configcli#reconcileDefaultLayer`
- `internal/configcli#editOne`
- `internal/configcli#copyStagedToHub`
- `internal/configcli#TestDispatchSetProfiles`
- `internal/configcli#TestConfigOverRealHub`
- `internal/configcli#TestCommand_FromNonGitDirectory`
- `internal/configcli#TestEditOne`
- `internal/configcli#TestDispatchHubWideBoard`

**Extends:**
- `internal/configcli/doc.go`

**Uses:**
- `plan:internal/configreg#CheckModuleName`
- `plan:internal/configengine#MovedAwayName`
- `internal/configreg#Module`
- `internal/configsync#HubWideOptions`
- `internal/configcli#runReconcileCLI`
- `internal/configcli#snapshotFile`
- `internal/configcli#rollBack`
- `internal/configcli#hubFileLoadRefusal`
- `internal/yamlengine#LeafPaths`

**Intent:**
Make `lym config` refuse the old module name and an editor save holding a moved-away key, check a profiles write against old names, and let the operator's default-layer reconcile remove the hub `tapestry.yaml` stub (D3, D5, and the added entry "F4: editor saves refuse a moved-away key too").

`Command`'s argument check runs `configreg.CheckModuleName(args[0])` ahead of its unknown-subcommand refusal, so `lym config tapestry --set implementer=weaver` is refused naming module `jacquard` and `lym config jacquard`, and writes nothing; an argument no module ever held keeps the unknown-subcommand refusal.
The reconcile help text in `Command` that says the loom or tapestry config names the loom or jacquard config; `lym config --help` lists `jacquard` and `motif` and no `tapestry`, since it lists `configreg.Names()` (acceptance review item).
`setChecked` and `checkHubModule` run the module's `CheckWrite` when it is set and `CheckLoad` otherwise, so a `lym config profiles --set` that writes `tapestry.implementer` into a profile block, at any layer, is refused naming the profile, the recipe and `jacquard.implementer`, and the file is put back (D4); the input that reaches it is that set, since Card 6's `checkProfiles` alone would move the name and pass.
`reconcileDefaultLayer` sets `HubWideOptions.RemoveRetiredStubs`, so `lym config reconcile --layer default --apply` from the hub's prime worktree removes a header-only hub `tapestry.yaml`; its board snapshot already covers every file of the board's config dir, so a failed apply restores the stub (D3).
This adds one removal path, bounded to a retired module's hub file that holds no key, run only by that command from the prime.

`refuseMovedAwayEdit` refuses a saved document holding a key the spec's `MovedAway` names: for the first of `yamlengine.LeafPaths(saved, nil, false)` that `configengine.MovedAwayName` answers, it returns `key <old full name> was moved to <new full name>; way forward: set it with "lym config <new module>"`, the names rendered through `configengine.KeyName`, so `loom`'s `discussion.max_bounces` names `motif.discussion.max_bounces` and `lym config motif`.
A spec with no `MovedAway` passes every document, so every other module's saves behave as before.
`editOne`'s worktree-layer path snapshots the worktree file with `snapshotFile` before `configengine.Edit`; after a save it reads the file, and on `refuseMovedAwayEdit`'s refusal puts the snapshot back with `rollBack`, syncs nothing and reports the refusal with the file named unchanged.
`copyStagedToHub` runs `refuseMovedAwayEdit` over the staged bytes beside `refuseDefaultDeniedEdit`, before the hub file is written, and wraps the refusal in `errHubFileLoad`: the hub file keeps its bytes, and `hubFileLoadRefusal` keeps the staging copy and names its path.
The default-layer save of a per-worktree module such as `loom` takes this path through `editHubWide`.
A local-layer save needs no check here: `configengine.Edit` runs Card 2's `ValidateLocal` over the saved file, refuses it and restores the previous file.
A load keeps warning of such a key and never refuses it (D5's bound).

`TestDispatchSetProfiles` gains a tier0 row setting `light.tapestry.tapestry.implementer=weaver`, refused naming `jacquard.implementer` with the profiles file unchanged; it adds under 0.05 s.
`TestCommand_FromNonGitDirectory` gains a tier0 row with the arguments `tapestry --set implementer=weaver`: it exits 1 with an error envelope naming `jacquard` and `lym config jacquard`, which the unknown-subcommand refusal would not; it adds under 0.05 s.
`TestConfigOverRealHub` (tier1) gains a subtest on its real hub: a pair's `loom.local.yaml` holding `discussion: {max_bounces: 1, timeout_min: 30}`, two keys the local layer accepts at values other than the template's, survives `lym config reconcile --apply` run through `runReconcileCLI` in the pair, moved to `motif.local.yaml`, with `loom.local.yaml` gone and a load of `motif` returning both values (acceptance, D2, D5).
A second subtest commits a hub `tapestry.yaml` holding `{plan: {max_bounces: 2}}`, runs `lym config reconcile --layer default --apply` from the prime, and asserts the hub `jacquard.yaml` holds the value and no `tapestry.yaml` remains, the pass removing the file it empties since `RemoveRetiredStubs` is set.
`TestEditOne` gains a tier0 row whose editor saves `discussion:\n  max_bounces: 1\n` into the worktree `loom.yaml`: it exits 1 with an error naming `motif.discussion.max_bounces`, runs no sync, and the file holds its seeded bytes, which a new field of the table asserts.
`TestDispatchHubWideBoard` gains a tier0 row for module `loom` at `--layer default` whose editor saves a `discussion: {max_bounces: 1}` block: it exits 1 with an error naming `motif.discussion.max_bounces` and the staging copy's path, calls the commit seam once with its write refused (`wantCommits: 1`, as the table's other refused editor rows assert), and the hub `loom.yaml` keeps its seeded bytes.
The two rows add under 0.1 s.
`doc.go` gains a line on the old module name's refusal, the refusal of an editor save holding a moved-away key, and the stub removal.

**ImpactSummary:** The config command refuses one more argument, profile writes check old names, editor saves at the worktree and default layers refuse a moved-away key, and the default-layer reconcile removes a keyless retired-module hub file.
