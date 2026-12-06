Fixed: `TestShipped_RowsKeepTheGateFactsOfEachLanguage/python` expected an empty `FarmLanguage`.
The python row now owns a farm block, as the decision record requires, so the test now expects `FarmLanguage: "python"`.
Committed as `fix: expect the python row's farm language in the shipped gate facts`.
`lym gate test --gate darn-write` passes: tier1 ran 40981 tests, none failed.

Left: nothing.
