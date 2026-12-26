```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Affected set, per change**

1. **`buildinfo.Checkout` and the deploy stamp**
   - Covered: `buildinfo` doc, `PATTERN-leaf-packages` row, overview row, `tools/deploy` doc, stamp test.
   - The only builder of the dev channel is `tools/deploy`. The `farmlive` tests build production only.
2. **`RefuseDevBuild` / `DevBuildLeaves`, the one decision**
   - Covered: `sandboxhub` doc, `creelconfig` doc and field comment, overview, getting-started, `PATTERN-config-layers`.
   - Not covered: the comment in `creelconfig/template.yaml` (finding 3).
   - `contracts/stencils/loom/loom-fragment-run-limits.md` describes only what run sessions may do, so it stays true.
   - `sampler-template-agent.md:46` bars dev builds from its own hub, so it stays true.
3. **`hubreconcile.Ensure` returns nil and writes nothing**
   - Covered: package doc, the function doc comments, the allowed-imports test, and callers in `preflightshed`, `battencli`, `hubgeom`, `beamcli` and `merge_verbs`, which go on with the config as it stands.
   - `ReconcileCellNames` is reworded for the case.
   - Not covered: the other renderers of the same heddle pages (finding 1).
4. **Stencil and spec seeding, and `lym stencil sync`**
   - Covered: overview lines on both, and the `sync` help. The `stencilstore` doc stays true.
5. **New rule in `PATTERN-config-layers`: code that writes from the binary's own templates asks first**
   - Covered: `hubreconcile`, the seeding, clone, `fabric reconcile`, `config reconcile --layer default`, `stencil sync`.
   - Not covered: `lym config preset` (finding 2).
   - The line dropped about renames with no marker is still stated in `internal/hubreconcile/doc.go:64` and `:106`, so nothing is lost.
6. **`lym config reconcile --layer default --apply` refuses**
   - Covered: verb help and a test row.
   - Not covered: the `configcli` package doc (finding 4).
7. **The four refusing verbs**
   - Covered: help of `beam start`, `beam start-goal`, `adopt` and `machine start`; `machinecli` doc; overview.
   - Not covered: `adoptcli` and `beamcli` package docs (finding 4).
8. **`machine start` help reworded**
   - "From any directory" and the launcher warning still stand in the overview and in `machinecli/doc.go`.
   - The cuts fit the 2000-byte cap on help text (`cmd/lym/clitree_test.go:173`). No finding.
9. **Clone and `fabric reconcile`**
   - Covered: `fabriccli` doc, `reconcile` help, `hub_config_detail` assertion.
10. **Declared PATTERN changes, stencil wording, commit messages**
    - None are declared, no stencil is changed, and no commit carries a departure trailer.

**Findings**

1. **MEDIUM, design.** `internal/heddlecli/verbs.go`, `saveLocked`; `internal/heddleengine/replayer.go`, `Apply`
   - A dev build still writes rendered pages in a hub that is not its sandbox. Only the walk's `renderHeddleFiles` is gated.
   - `lym heddle set` and `lym heddle remove` render every `BoltFiles()` page. The replayer does the same on a records replay.
   - Those pages show the running binary's shipped entries and orch role, so the dev build's own text lands in tracked board files. The entry says "no rendered page".
   - Evidence: `verbs.go` (the `BoltFiles()` loop at line 626), `replayer.go:113`, `heddleengine/orchprompt.go:52-54`. The search for callers of the decision shows neither package asks it.
   - Fix: ask the decision before rendering these pages, and leave the page as it stands while the operator's `heddle.json` entry is still saved.
2. **MEDIUM, design.** `internal/configcli/doc.go`, section "Presets" (the `lym config preset` verb)
   - The verb writes the binary's own language-table preset into the hub's default layer, commits it, and never asks the decision.
   - That breaks the rule this diff adds to `PATTERN-config-layers`: code that writes tracked config "from the running binary's own templates" asks first. The change description does not list it as left out.
   - Evidence: the "Presets" section of `internal/configcli/doc.go`; `pattern/PATTERN-config-layers.md:19-21`; in `configcli`, only `reconcile.go:51` asks. I read the verb's package doc, not its code.
   - Fix: refuse there as `config reconcile --layer default --apply` does. A row in the existing refusal table can hold the case.
3. **LOW, consistency.** `internal/creelconfig/template.yaml:3`
   - The comment on `sandbox_hubs` lists everything the key grants, but not the new grant: a dev build made in this hub may bring those hubs up and write their hub-wide files.
   - It is the text an operator reads when setting the key, and the refusal sends them to that key. The Go field comment and package doc were updated and this was not.
   - Fix: add the grant to the comment.
4. **LOW, consistency.** `internal/adoptcli/doc.go`, `internal/beamcli/doc.go` (section "start-goal"), `internal/configcli/doc.go` (section "Reconcile")
   - The entry asks to keep the packages' `doc.go` files true, and these three do not mention the new refusals.
   - `beamcli/doc.go` lists what `start-goal` refuses without the dev build. `configcli/doc.go` says `--apply --layer default` passes the write guard and commits. `adoptcli/doc.go` describes the adopt and the check with no such refusal. `machinecli/doc.go` did get its line.
   - Fix: one sentence in each.

**Tool calls (5)**
- Search for `sandbox_hubs`, dev-channel stamps and dev-build wording: templates, stencils and test builders were not in context.
- Package docs of `adoptcli`, `stencilcli`, `beamcli`, `configcli` and `stencilstore`: not read before.
- `heddlecli/verbs.go` and `heddleengine/replayer.go`: context held only the caller list.
- Docs, pattern and guard search for the changed verbs, plus `hubreconcile`'s dependencies: not searched before.
- `creelconfig/template.yaml`, the help cap, the rest of the package docs and the overview's `machine start` text: needed to settle findings 3 and 4 and the help cuts.

I created no throwaway repository.
