```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens. I checked that the fix covers every member of each set-shaped finding.

**Findings left unchecked by a search of their own:** F4, F5, F8, F11, F13, F15, F16, F20. None of them got a dedicated rerun. F4's `Unattended` consumers and F2's settle routes appeared in the third search, which showed no missed route.

1. **LOW**: `internal/shedadapters/bouncerdecision.go:143` (F19 set).
   - The `escalateUndecided` comment still says "Only the parent may accept such a round, and the detail names the decision-class findings".
   - The fixer reworded the same claim at the two sibling comments (`settleDecisionAccept`, `holdAcceptOverOpenEntries`) and in both detail strings, to "no automatic accept passes".

2. **LOW**: `internal/shedadapters/bouncer.go:161-164` and `:307` (F18/F19 set).
   - The `BlockingEscalates` field comment still says it hands the round "to the run's parent with cause budget", and "the parent accepts it or orders another round".
   - The constructor doc says "A spent budget then escalates to the parent instead".
   - The arbiter now settles these first, and the spec text was changed to say so.

3. **LOW**: recipe comments beside `blocking_escalates: true` (F18 set).
   - `contracts/recipes/darn-recipe.yaml:195-196` says "sends a spent budget with an open BLOCKING finding to the run's parent, which accepts it or orders another round".
   - `contracts/recipes/sampler-recipe.yaml:150` and `contracts/recipes/jacquard-recipe.yaml:399` open with the same sentence.
   - These are siblings of the `shed-recipe-spec.md` lines that F18 rewrote.

4. **LOW**: `docs/overview.md:1539` (F18 set).
   - It says "a round with an open BLOCKING finding escalates to the run's parent instead of being accepted".
   - It names neither the arbiter's settle nor that `unattended`, or a level that cannot be read, applies this on every perch.

F17: the second search found no other orch-role line that treats cause `budget` as a fault. `loom-template-arbiter.md:81` ("deciding nothing at cause `budget`") lists parts of the brief that do not bind the arbiter, so it is consistent.

Tool calls (4 of 6):
- A grep for parent-only budget wording across code, contracts and docs: my context held only the earlier, narrower search.
- A grep for budget statements in the orch-role and stencil text: only line 218 of the role had been read.
- A grep for arbiter settle routes and `Unattended`/`BlockingEscalates` consumers: no such list was in my context.
- Reads of `loom-template-arbiter.md:78-125`, the `bouncer.go` and `bouncerdecision.go` comment spans, the recipe comment and `docs/overview.md`: these spans were not in my context.
