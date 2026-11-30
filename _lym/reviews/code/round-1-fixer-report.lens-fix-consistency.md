```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the fix change set against its surroundings.

1. **LOW**: `internal/loomshed/doc.go` (Dependency-Await paragraph) and the `NewDependencyAwait` doc comment in `dependencyawait.go`.
   - Both still say "a re-entry skips each step whose mark the record holds".
   - The new `keptRealignedMark` breaks that: a working `realigned` mark the committed record lacks is cleared and step 6 runs again.
   - Only the `realign` method comment says so. The `loomshed/doc.go` edit added the over-cap sentence alone.

Nothing else found in the surroundings I checked: the recipe comment, `docs/overview.md`, the `shedrecipe`, `landingshed` and `driftengine` docs, the ahead-align stencil and the other capture/defer admission texts agree with the change.

Outside my lens, for the correctness judge: `showOverCap` commits the clear before the engine writes the Stuck status. A crash between the two still loses the over-cap Stuck, which is part of F2's stated premise.

Tool calls:
- `git diff main...HEAD` on the recipe, overview and package docs, plus a grep of the stencils for realign text: my context held only their file names.
- Grep for "capture halt" texts across docs, contracts and `internal`: my context lacked the sibling sites of the F10 help text.
