```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, I traced what it forces outside the touched lines.

**Per change, the set found and whether it is covered**

1. **`template.yaml`: `wide` moves from `cost` to `dag`.**
   - `internal/batcher/config_test.go` `TestProfileWeights`: covered, updated in the diff.
   - `internal/loomcli/wiring_test.go:328`: covered. It checks only the name `wide`, which still holds.
   - `internal/websterengine/config_test.go:93,102,122`: covered. These set `BatchProfile` to `wide` by name only.
   - `internal/websterengine/template.yaml:6`, the `batch_profile` comment: covered. It reads "few large batches pay off", which is still true.
   - `docs/overview.md` webster and batcher bullets: covered, updated in the diff.
   - `internal/batcher/doc.go`, `dag.go` `NewDAG`: covered, updated in the diff.
   - `contracts/specs/implementer-spec.md:38`: **not covered.** It still says "Webster's template names the `wide` cost profile" (F1).
   - The config, YAML and configengine tests that write `profiles.wide` read their own fixture documents, not the template. Unaffected.
2. **`rebaselineBatches`: kept cards looked up by id, tail is every card outside them.**
   - `Rebaseline` itself (the `current` and `numbers` loop) is keyed by `BatchIdentity`, the first card's number. Covered: the numbers stay unique.
   - `autoRebaseline` (`autorebaseline.go:64`) is the caller and is unchanged. Covered.
   - `runplan.MapPartition` and `ExecutionBatches` already map by id. Covered.
   - `predecessorDigestLine` (`beginbatch.go:191`) works by execution position. Covered.
   - `runplan.LastBegunCard` (`begun.go:57`) takes the highest card id of any begun batch. So `loom insert-card`/`remove-card` (`loomcli/renumber.go:142`) already refuse a position at or before a kept non-adjacent card. Covered.
   - The "follow-up card after the last begun batch" landings (`rebaseline.go:27,39`, `webstercli/rebaseline.go:40`, the loomshed gates and the rubric stencil): covered. The insert-card guard enforces the right bound, so the wording still leads to an accepted placement.
   - The `webstercli/rebaseline.go` help text ("cards outside them"): covered, updated in the diff.
   - `websterengine/doc.go` Rebaseline section: covered, updated in the diff.
3. **`partition.go`: the `batchCards` doc says "a subset of them in plan order".** Callers are `formBatches` and `rebaselineBatches`. Covered.
4. **Repository rules.**
   - PATTERN-config-key-names: the new doc comments name `batcher.profiles.wide.weights.batch_growth` and `batcher.profiles.dag.weights.batch_growth` in full. Compliant.
   - Declared PATTERN changes: none declared, none required.
   - Commit trailers: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers in the range, and none is needed. The `config_test.go` assertion change re-pins the new intended values; it loosens nothing.

**Findings**

- **F1 — MEDIUM, consistency.** Location: `contracts/specs/implementer-spec.md:38`.
  - Summary: the implementer spec still says "Webster's template names the `wide` cost profile". After this diff, `wide` is the `dag` batchifier (`internal/batcher/template.yaml`, `wide: batchifier: dag`). The spec now misdescribes webster's default grouping. The change description's Docs bullet says the docs describe the new default, but this spec was left out.
  - Evidence: `contracts/specs/implementer-spec.md:38`; `internal/batcher/template.yaml` hunk at line 4.
  - Fix: reword line 38 to say webster's `wide` profile also uses the dependency-graph batchifier, priced at each batch's position in the session a fork inherits, while weaver's `dag` profile prices per cold session.

**Tool calls**
1. Grep of contracts, `docs/overview.md`, websterengine, webstercli, loom* and runplan for contiguity and "after the last begun" wording. My context had no search of the stencils, specs or recipes.
2. Grep of `internal/loomcli/renumber.go` for the begun-batch guard. The insert-card path is one hop beyond the manifest.
3. Read of `runplan.LastBegunCard` (`internal/runplan/begun.go:57`). The guard's bound definition was not in context.

I created no throwaway repositories.
