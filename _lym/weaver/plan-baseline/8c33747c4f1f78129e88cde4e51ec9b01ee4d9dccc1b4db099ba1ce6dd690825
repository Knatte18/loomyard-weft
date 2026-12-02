# Card 5 — jacquard-motif-prose

**Prosa:**
- `contracts/stencils/loom/loom-fragment-parts-light.md`
- `contracts/stencils/loom/loom-fragment-parts-medium.md`
- `contracts/stencils/loom/loom-template-discussion-advisor.md`
- `contracts/stencils/loom/loom-template-discussion-chair.md`
- `contracts/stencils/loom/loom-template-parts.md`
- `contracts/specs/implementer-spec.md`
- `contracts/specs/llm-model-spec.md`
- `contracts/specs/loom-parts-spec.md`
- `contracts/specs/shed-recipe-spec.md`
- `contracts/orchrole/orch-role.md`
- `docs/overview.md`
- `internal/heddleengine/glossary.md`

**Intent:**
Rename every `tapestry.<key>` and `loom.discussion.<key>` config key in the stencil, spec, orch-role, overview and glossary prose to its `jacquard.<key>` or `motif.discussion.<key>` name, and every `lym config tapestry` to `lym config jacquard`, with `lym config motif` where the prose sets a Discussion key (D6).
A mention of the recipe `tapestry`, a profile's recipe block or a `_lym/discussion/` path stays.
No test reads this prose and the key-name scan reads production Go string literals only, so the card stands apart from Card 4, whose Go, recipe and test changes must land together; it follows Card 4 so the names it writes already exist.
Card 4's repository search, run over these files after the card, finds only hits that stay.
