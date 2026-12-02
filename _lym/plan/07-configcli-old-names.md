# Card 7 — configcli-old-names

**Edit:**
- `internal/configcli#Command`
- `internal/configcli#setChecked`
- `internal/configcli#checkHubModule`
- `internal/configcli#reconcileDefaultLayer`
- `internal/configcli#TestDispatchSetProfiles`
- `internal/configcli#TestConfigOverRealHub`
- `internal/configcli#TestCommand_FromNonGitDirectory`

**Extends:**
- `internal/configcli/doc.go`

**Uses:**
- `plan:internal/configreg#CheckModuleName`
- `internal/configreg#Module`
- `internal/configsync#HubWideOptions`
- `internal/configcli#runReconcileCLI`

**Intent:**
Make `lym config` refuse the old module name, check a profiles write against old names, and let the operator's default-layer reconcile remove the hub `tapestry.yaml` stub (D3, D5).

`Command`'s argument check runs `configreg.CheckModuleName(args[0])` ahead of its unknown-subcommand refusal, so `lym config tapestry --set implementer=weaver` is refused naming module `jacquard` and `lym config jacquard`, and writes nothing; an argument no module ever held keeps the unknown-subcommand refusal.
The reconcile help text in `Command` that says the loom or tapestry config names the loom or jacquard config; `lym config --help` lists `jacquard` and `motif` and no `tapestry`, since it lists `configreg.Names()` (acceptance review item).
`setChecked` and `checkHubModule` run the module's `CheckWrite` when it is set and `CheckLoad` otherwise, so a `lym config profiles --set` that writes `tapestry.implementer` into a profile block, at any layer, is refused naming the profile, the recipe and `jacquard.implementer`, and the file is put back (D4); the input that reaches it is that set, since Card 5's `checkProfiles` alone would move the name and pass.
`reconcileDefaultLayer` sets `HubWideOptions.RemoveRetiredStubs`, so `lym config reconcile --layer default --apply` from the hub's prime worktree removes a header-only hub `tapestry.yaml`; its board snapshot already covers every file of the board's config dir, so a failed apply restores the stub (D3).
This adds one removal path, bounded to a retired module's hub file that holds no key, run only by that command from the prime.

`TestDispatchSetProfiles` gains a tier0 row setting `light.tapestry.tapestry.implementer=weaver`, refused naming `jacquard.implementer` with the profiles file unchanged; it adds under 0.05 s.
`TestCommand_FromNonGitDirectory` gains a tier0 row with the arguments `tapestry --set implementer=weaver`: it exits 1 with an error envelope naming `jacquard` and `lym config jacquard`, which the unknown-subcommand refusal would not; it adds under 0.05 s.
`TestConfigOverRealHub` (tier1) gains a subtest on its real hub: a pair's `loom.local.yaml` holding `discussion: {max_bounces: 1, timeout_min: 30}`, two keys the local layer accepts at values other than the template's, survives `lym config reconcile --apply` run through `runReconcileCLI` in the pair, moved to `motif.local.yaml`, with `loom.local.yaml` gone and a load of `motif` returning both values (acceptance, D2, D5).
A second subtest commits a hub `tapestry.yaml` holding `{plan: {max_bounces: 2}}`, runs `lym config reconcile --layer default --apply` from the prime, and asserts the hub `jacquard.yaml` holds the value and no `tapestry.yaml` remains, the pass removing the file it empties since `RemoveRetiredStubs` is set.
`doc.go` gains a line on the old module name's refusal and the stub removal.

**ImpactSummary:** The config command refuses one more argument, profile writes check old names, and the default-layer reconcile removes a keyless retired-module hub file.
