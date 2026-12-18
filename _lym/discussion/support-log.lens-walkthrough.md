```yaml
lens: walkthrough
outcome: reported
```

The walkthrough found two broken mechanisms and two gaps: D3's second clone can lose or drop a board commit, and D2's new one-repository shape collides with an existing shape's key.

**Findings**

1. **BLOCKING — D3 (second clone in a template): the second clone's own board push is lost.**
   - Case: a registration with base `.` plus pair `b`, a Build function, then the second clone.
   - Steps as written:
     1. `cloneHub` ends every clone by running `fabricengine.NewBolt(res.BoardDir).Push(...)` to push "the clone's board commit".
     2. A second clone made after Build can therefore move the records bare's board branch past the first hub's board HEAD.
     3. D3 then runs the existing build check, which fails unless the first board's HEAD is the bare's tip, so the template cannot build.
     4. If the check passed anyway, the copy amends the first board's HEAD and runs `push --force origin HEAD`. That rewinds the bare past the second clone's commit.
     5. "Brings the second hub's board to that pushed tip" then throws that commit away on the second hub too.
   - End state: either no template, or a second hub that differs from what `hubforge.CloneSecond` gives today. That misses D3's purpose of standing in for the per-test clone.
   - Fix: after the second clone, bring the first board up to the bare's tip, then run the check. The fold must keep the second clone's commit, by rebasing the fold onto the tip or by folding before the second clone is taken.
   - Evidence: the comment in `internal/hubforge/hub.go` `cloneHub` saying "the hub-wide commit is pushed here", plus `requireBoardAtUpstreamTip` and `commitRelocatedBinding` in `template.go`.

2. **MEDIUM — D2 (one-repository shape): its name collides with the existing `.` shape.**
   - Case: `Shape{Anchor: ".", one-repository mark}` added to `Shapes()`.
   - `Shape.name()` is `Anchor + "+" + strings.Join(Pairs, ",")`, so both the new shape and the existing two-origin `.` shape are named `.+`.
   - `shapeRegistrations` is keyed by that name, so one shape silently overwrites the other in the map.
   - The record says only "a shape gains a one-repository mark". It does not say the mark becomes part of the shape's name and template key.

3. **MEDIUM — D7 (before figure): "the stored baseline at the part's merge base" cannot be looked up.**
   - The baselines live in `_bolt/.lym/gate/package-baselines.json`, which is machine cache under `.lym`, not a tracked file. No merge-base version of it exists.
   - Every landing lowers it, including this part's own Finalize and any landing of `git-lookups-in-process`.
   - So the before figure depends on when it is read.
   - Fix: say when the part records the before figure, such as the tier 2 row read at the part's start, and where it writes it down before its own landing lowers the baseline.

4. **LOW — D2 (one-repository template): which origin the build copies is not named.**
   - `buildTemplateIn` copies two bares, warp and weft, from `buildBareTemplate`. `NewOneRepoHub` uses the code bare alone, through `CopyCodeBare`.
   - The record says "the same clone" but not that the template's one origin is a copy of the code bare.

**Each decision, the case walked, and the result**

- **D1:** base `.`, with pair `b` added in Build via `AddPairWith` with `SkipPush` and `Beam`. `Topology.Add` writes nothing to the board, so the build's board check holds. Purpose met.
- **D2:** a `.` one-repository registration with one pair. Met for the board check and the fold, since the record already covers the `refs/lym/` upstream. Broken on the shape key (finding 2).
- **D3:** a `.` hub with a second clone, case above. Purpose not met (finding 1).
- **D4:** two `landingshed` tests on `task` plus `parent`, one adding `second-task` per test. Met.
- **D5:** a `pairteardown` test that removes the pair. Its own `CopyRegistered` copy is untouched by other tests. Met.
- **D6:** the four parts in order, with part 1 landing hubforge's changes before any other part copies them. Met.
- **D7:** `fabricengine`'s tier 2 `git_calls`. Before figure undefined (finding 3); the target arithmetic itself holds.
- **D8:** `fabricengine`'s per-test `AddPair` sites folded into one Build closure. The source site count falls and the cap does not rise. Met.
- **D9:** part 4 sets the preamble and index entry to `acted-on`. Met.

**Tool calls made**
1. Read `cloneHub`, `copyBares` and `CopyCodeBare` in `internal/hubforge/hub.go`. My context had only their signatures, not whether a clone pushes a board commit or which bare a one-repository hub copies.
2. Searched for `SkipPush` and `Build:` in the `battencli` registrations and in `fabricengine`. I needed to know whether a `SkipPush` pair leaves a board commit unpushed, which would break the template's board check.
3. Read the top of `internal/fabricengine/add.go` (`AddOptions`), grepped it for board writes, and read `AddPairWith` in `hubforge/hub.go`. This confirmed that a pair add commits nothing to the board.
