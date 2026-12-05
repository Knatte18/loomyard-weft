Both failures came from the new clean gate on the Describe row. I fixed both in one commit, and `lym gate test --gate darn-write` now passes (tier1 and tier0), as does `lym loom lint-comments`.

- `TestEscalation_PerchBudgetOneWithAutoAccept/the_fix_half_passes`: the real Describe row now runs the clean gate, and `git status` fails in the fixture root, which is not a repository. Parent-Align and Describe now share the fake always-done producer in this test. The test is about the accept reaching Describe, and the sibling escalation tests already fake that row.
- `TestTapestryBlocks/rows`: `testdata/tapestry-rows-before-motif.yaml` is a frozen copy of the pre-block recipe, and its Describe row lacked the clean gate the recipes now carry. I added the gate there.

Nothing left unfixed.
