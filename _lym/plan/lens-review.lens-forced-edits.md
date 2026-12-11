```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits. I checked what each card's change forces outside the members it lists: callers, tests, docs and prose.

1. **MEDIUM** (Card 3, extra round reads the hard-cap fact; Card 8, cells move; D2). The arbiter stencil goes wrong and no card lists it.
   - `contracts/stencils/loom/loom-template-arbiter.md:138-139` says that where the extra round is open, the round "goes to the operator unless you grant the segment one more round". It also says the brief and notice "name the round as the operator's alone".
   - After card 3, `ExtraRoundOpen` reads `AtHardCap` rather than the operator-alone mark. After card 8, at `full` with no override, `accept-held` reads `orch`, so `HardCapOperatorAlone` answers false.
   - So an open extra round now belongs to a round that is not marked and goes to the orch, and its brief offers the accept. Both stencil sentences become false.
   - Fix: add the stencil to card 8, or to card 3, which changes the rule. It should say the round goes to the orch, or to the operator only where `accept-held` reads held.

2. **LOW** (Card 12, `AutonomyTableKeys` moves to hubgeom). The card's import claim is false.
   - The card says hubgeom "already imports `beamsetting`, `configengine`, `loomengine`, `driftengine` and `dobbyengine`".
   - `grep` over `internal/hubgeom/*.go` finds only `internal/loomengine`; driftengine is not imported.
   - The move still builds: `go list -deps ./internal/driftengine` holds no `internal/hubgeom`, so the new import makes no cycle. Only the claim needs correcting.

3. **LOW** (Card 15, `pattern/PATTERN-autonomy-table.md`). One background sentence goes stale.
   - `pattern/PATTERN-autonomy-table.md:22` says "`beamcli`'s table renderer names each config key in full".
   - Card 12 moves that key-name map to `hubgeom#AutonomyTableKeys`, and the board render (card 13) uses it too.
   - Card 15's rewrite of this file lists the overrides, the reading and the enforcement, but not this sentence.
   - Fix: card 15 names hubgeom's key map as the shared source for `lym beam autonomy` and `AUTONOMY.md`.

Tool calls beyond my context:
- Grepped test callers of `Decide` and `RenderActions`, every `FullAutonomy` reference, the callers of `AutonomyWithRefusal`, and the sheddriver, autonomyengine and arbiterstop fakes. I needed test-side callers and fakes the exploration only sampled.
- Ran `lym quarry resolve` over the cards' glyphs. Its output was flooded and unreadable. The rubric asks me to confirm each listed glyph.
- Ran `quarry resolve` again (the output-parsing step failed), plus hubgeom's imports and the package clauses of the test files. This confirmed the `_test` handles and the import claim.
- Ran `quarry resolve` a third time, filtered, with a `go list -deps` cycle check on driftengine. The filter printed no unresolved glyph, but it was not confirmed to match quarry's output format, so the glyph check stays unconfirmed. The cycle check found none.
- Grepped docs and prose for the operator-alone mark, the text about lowering the level, the "most restrictive" wording and fingerprint pins. The exploration covered `internal/` text only.
- Read `loom-template-arbiter.md:128-145` and `TestFingerprint`. This confirmed the stale stencil, and that the fingerprint test pins no golden hash.
