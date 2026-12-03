verdict: fixed

## Parent changes

## Fixes

- `43e7073ad` — fixed the build error the earlier gate log named: two `sessionKind` calls the merge brought in used the old two-argument signature. They now pass the row name the same way as the status-line call in each function.
- `14fdb807c` — fixed `TestCLIForm_EveryCommand`: the merged `deathCause` sentence took the `lym shuttle run` long help to 2088 bytes, over the 2000-byte cap. The output-file paragraph and the example captions now say the same in fewer words.
- `132193f18` — fixed `TestMultiLLMEntry_ComposedTable`: the multi-LLM producer fills the table's row name from its row, so the test's expected table now has `RowName: "Row"`. The comparison is still exact, so no check is loosened.
- `lym gate test --tier 2 ./cmd/lym ./internal/shedrecipe ./internal/shuttlecli`: both landing-gate tests now pass. One other test fails, `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`, on `internal/fabricengine.Fabric.warpWorktreeDirty`, which no production code calls. That code is the same on `main`, the task base and the pre-merge task head, and the landing failure record does not list the test, so this fix leaves it alone.
