```yaml
lens: way-forward
outcome: reported
```

Way-forward lens report: for each refusal, stop or recovery step the cards add, whether its named next step can succeed.

**Findings**

1. **BLOCKING — Card 5, D8 "the lookup reads a refused cell as unset, logs a warning".** Card 5 puts the override check in `LoadConfig`, so a bad override stops every reader of the beam config, not just the write that added it.
   - The card says `LoadConfig` "refuses ... each entry `checkAutonomyCell` refuses".
   - `LoadConfig` also runs at runtime, outside config writes:
     - the dobby: `internal/beamcli/dobbydeps.go:560`
     - the autonomy module: `internal/beamcli/dobbyautonomy.go:107`
     - the board render: `internal/hubgeom/beammodes.go:250` and `:291`
     - adopt: `internal/adoptcli/fixloop.go:381`
     - batten: `internal/battencli/dobbyreads.go:115`
   - So one hand-edited bad override fails the config load of every worktree whose stack holds that file, and in the Bolt file that is the whole hub.
   - It also blocks card 13's page, since the beam modes read fails, so the refused override never shows in `AUTONOMY.md` as D8 asks.
   - The hub-file way forward is still runnable, but the stop is far wider than D8's warn-and-read-unset.
   - Fix: run the override check through the write path only. `configreg.Module` has `CheckWrite`, which `setChecked` runs in place of `CheckLoad`. Leave `LoadConfig` passing over `autonomy_cells`, so the lookup's read-as-unset is the only runtime answer.

2. **MEDIUM — Cards 5, 6, 12 and 13: the refused-override way forward for a Bolt-file value cannot succeed.**
   - `checkAutonomyCell`'s ways forward say `lym config beam --unset autonomy_cells.<name>` or `--set`, with no layer.
   - Card 6 copies that text into `RefusedOverride.WayForward`, and cards 12 and 13 print it in `lym beam autonomy` and `AUTONOMY.md`.
   - Only `LoadConfig` adds the hub-file wording (`--layer default` from the prime). The lookup never passes through it.
   - For an override in the prime's Bolt file, a plain `lym config beam --unset`:
     - run in a beam, writes that beam's worktree file;
     - run in the prime, writes the prime's worktree layer, not the default layer, which is the Bolt file (`internal/configcli/configcli.go:271`, `case configengine.LayerDefault`).
   - Either way the refused entry stays.
   - Fix: `checkAutonomyCell`, or the lookup, picks the way forward by source. A Bolt source names `lym config beam --layer default ...` from the prime; a beam source names the beam's worktree.

3. **MEDIUM — Card 7 and card 8, `RoundHeld`'s hold note.** The note's way forward cannot settle the two holds these cards create.
   - Card 7 makes `RoundHeld` hold over an unread level (unread verdict `held`). After card 8, a read level holds only under an `accept-held@full` override or an unread place.
   - The note still says "the operator settles the round, then lifts the hold with `lym tender resume <slug>`" (`internal/arbiterstop/heldround.go`, `RoundHeld`'s `wayForward`).
   - For these causes the round has no settle to take:
     - the accept is still refused (card 10) while the cause stands;
     - the continue is spent (`ContinueSpent`), which is `RoundHeld`'s own precondition.
   - So the note sends the operator to a step that fails, and no card edits it.
   - Fix: card 7, or card 8 or card 10, gives `RoundHeld` the cause and fix that `acceptHeld` gets in card 10: fix the `beam.autonomy` value, fix the unread place, or change the override.

4. **MEDIUM — Card 8 and card 10, `circlingWayExtraRound`.** After card 8 this way forward routes a round to the operator that the orch can settle.
   - It says "without an open extra round the round at the hard cap is the operator's, so hand the stop on" (const block in `internal/loomcli/circling.go`).
   - After card 8, a round at the hard cap at `full` with no override goes to the orch (`accept-held` reads `orch`) and is not the operator's.
   - When the extra round is closed, for example a grant already spent or no open BLOCKING finding, the orch can run `lym loom circling accept`. The refusal instead tells it to hand the stop on.
   - Card 10 rewrites only `circlingWayFull` and `circlingWayFinalizeFull`, and no card touches this one.
   - Fix: card 10 rewords it to name the accept that the `accept-held` row allows, and the hand-on only where that row reads held.

5. **LOW — Card 3, the `operatorSettles` and `decideVerbs` texts between cards 3 and 8.**
   - From card 3 on, the brief tells the operator to "change what sets that cell, the `accept-held` override in `beam.autonomy_cells` ... or a beam.yaml that does not read".
   - Until card 8, `accept-held@full` is shipped `held`, so a correctly read beam with no override has nothing to change. The level-lowering step was removed and nothing replaces it.
   - A run landing between the two cards' commits leaves a hard-cap round with no named step but raising the cap.
   - Fix: cards 3 and 8 commit as one batch, or card 3 keeps the old text and card 8 rewords it.

6. **LOW — Card 10, the override way forward "the operator changes or unsets that override".**
   - It names the source path but not the layer or command.
   - For a Bolt source, the only write that lands is `--layer default` from the prime. This is the same root as finding 2.

7. **LOW — Card 11, the refusal and its test.**
   - The way forward says "the operator or the beam's orch runs the write in the beam's worktree".
   - The planned test refuses a worktree-layer write in the task pair, whose own beam.yaml the lookup never reads (D8). That pair hub has no beam, so the named next step points at a worktree that does not exist in that state.
   - Fix: phrase the way forward by target, or run the test row in a beam pair.

**Tool calls**
- One grep for the production callers of `dobbyengine.LoadConfig` and configcli's layer cases. My context did not show whether `LoadConfig` runs outside config writes, nor which layer a prime write takes.
