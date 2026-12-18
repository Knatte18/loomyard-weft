```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced each hubforge path that D2, D3, D7 and D8 touch, plus the paths that copy, check or read their state.

**Findings**

1. **MEDIUM — D2 (one-repository mark on `Shape`): the template key does not include the mark.**
   - The shape's `name()` is built from the anchor and the pair slugs alone.
   - That name is the key of both `shapeRegistrations` and `templateSlots`, so `{Anchor: ".", OneRepo: true}` and `{Anchor: "."}` both get the key `.+`.
   - The new shape would overwrite the two-origin one, or a `CopyHub` would get the wrong template.
   - A registration whose base is a one-repository `.` hub with pair `x` would also take the same key as a two-origin `.+x` built in the same binary.
   - Evidence: `name()` returns `s.Anchor + "+" + strings.Join(s.Pairs, ",")`, and `shapeRegistrations[shape.name()]` and `slotFor` both use it.
   - D2 should state that the hub kind is part of the template's key and fixture name.

2. **MEDIUM — D3 (second clone in a template): the second clone's own board push can leave the first board behind its upstream.**
   - Every `cloneHub` ends with `fabricengine.NewBolt(res.BoardDir).Push(...)`, which pushes the clone walk's hub-wide commit. The second clone runs that same path.
   - D3 builds the second clone after Build. `requireBoardAtUpstreamTip` then checks only the first hub's board against the records bare.
   - If the join commits anything, the check fails. If it runs before the second clone, the copy's amend and `--force` push from the first board drops the second clone's commit from the bare.
   - D3 does not say whether the second clone's walk commits to the board, or which board's tip the template must hold.
   - It should require both boards to end at the bare's tip in the template, with the first board fetched up to it after the second clone, or record that a join clone makes no board commit and cite the evidence.

3. **MEDIUM — D7 (the "before" figure): the stored baseline is not pinned to a commit, so "the baseline at the part's merge base" cannot be read.**
   - `package-baselines.json` lives in the Bolt's `.lym/gate` cache. It is not versioned with the code, and every landing on any branch lowers it.
   - When a part runs after `git-lookups-in-process` lands on main but its branch predates that landing, the stored figure is already lower than what the merge-base code costs.
   - The part's measured fall then understates its own saving, and it may "miss" a target it met.
   - The Open risks line says the merge-base figure absorbs this, but it does not: there is no merge-base figure on disk.
   - D7 should name the before figure as a measured run of the part's merge base, or the stored baseline read at the part's start with the parts kept rebased.

4. **LOW — D3 / D2 (where the second clone and the one-repository origin are built):**
   - `CloneSecond` and `CopyCodeBare` call `tb.TempDir()`, and `CloneSecond` also calls `RegisterTeardown`, which uses `tb.Cleanup`. Under `templateBuildTB` both are refused.
   - So neither helper can be reused inside a template build or a Build function. The template path must clone into a container under the template root and copy one bare there itself.
   - D3 already puts the second clone in hubforge's build, so this holds. The record could still say that `CloneSecond` called from a Build function fails, so no package tries it.

5. **LOW — D3 (copying a template with a second clone):**
   - `hubAt` rebases a single `primeCwd` and a single `Hub` and registers one teardown, and `hubTemplate` stores one hub.
   - D3 needs the template to keep the second clone's Hub and prime cwd too. The record says both hubs are handed back and both teardowns registered, which holds once the template stores both.
   - This is a note, not a break.

**Paths traced**

- D1 (pairs through Registration): `buildTemplateIn` runs `AddPair` for the base pairs, then Build, then `AddPairWith` with `SkipPush`. Survives.
  - `requireBoardAtUpstreamTip` checks the board only, so pair branches left unpushed by `SkipPush` pass it. Survives.
  - `packRepositories` and `gitDirsUnder` cover the pair worktrees' git directories. Survives.
  - `relocateHub` rewrites the pair `.git` and `gitdir` files. Survives.
- D2 (one-repository base):
  - `shapeRegistrations` / `slotFor` keys: break (finding 1).
  - `buildTemplateIn`'s two-bare copy and `cloneHub(..., false)`: these need the single-bare, `singleRepo` path. That is design work D2 already states. Survives as decided.
  - `requireBoardAtUpstreamTip` reads `refs/heads`: D2 changes it. Survives.
  - `commitRelocatedBinding`'s `push --force origin HEAD`: D2 changes it. Survives.
  - `fingerprint` / `SharedHub` on the new shape: survives.
  - No test outside `template.go` iterates `Shapes()`, so adding a shape breaks no reader. Survives.
- D3 (second clone):
  - `cloneHub`'s `Bolt.Push` for the second clone: breaks (finding 2).
  - `forgetCloneCorrespondence` amends only a local prime commit. Survives.
  - `relocateHub` rewrites the second container under the root. Survives.
  - `findRootReference`: survives.
  - The fold, then fetch and reset of the second board: survives, because both bindings name the same relocated warp bare.
  - `hubAt` and `RegisterTeardown` for one hub: needs extending (finding 5).
  - `templateBuildTB` refuses `TempDir` and `Cleanup`: finding 4.
- D5 (private copies for writers): `copyTemplate` and `requireUnpoisoned`. Survives.
- D7 (cost baselines):
  - Reading `package-baselines.json`: misread (finding 3).
  - The landing lowering a baseline: survives.
  - Costkit's trace count includes the once-per-binary template builds: survives, because the targets are net.
- D8 (builder cap): `scankit` counts only `CallExpr` selectors into hubforge and gitkit. A `hubforge.Registration` literal is not a call, and an `AddPairWith` inside a Build counts once. Survives; the cap need not rise.

**Tool calls**

- Read `template.go`'s pack, relocate, find-reference and fingerprint code: my context held only the first 260 lines and the copy functions.
- Read `hub.go`'s bare copies, the `Hub` struct, `cloneHub`'s tail and `AddPairWith`: my context lacked the board push inside `cloneHub` and the teardown code.
- Searched for `Shapes()` iterators and read how `buildercalls.go` counts: to check D2's closed-set change and D8's cap claim.
- Searched `hub_test.go` for `CloneSecond` board assertions: to settle whether a second clone pushes a board commit. Inconclusive, so finding 2 stands as stated.
