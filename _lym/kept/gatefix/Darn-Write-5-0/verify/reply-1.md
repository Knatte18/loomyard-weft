# Gate fix reply

## Fixed

- `internal/langtable` `TestShipped_PlanFactsResolveEachPlanLanguage`: the test still expected formatter `none` for the dotnet, python and typescript rows.
  Commit ea0054d92 gave those rows `dotnet-whitespace`, `ruff-format` and `node-package` in `languages.yaml`, as the decision record's formatter list requires.
  The test rows now expect `FormatterDotnetWhitespace`, `FormatterRuffFormat` and `FormatterNodePackage`.
  Commit 4bfa10221.

`lym gate test --gate darn-write` then passed: tier1 5834 passed, 0 failed; tier0 184 passed, 0 failed.

## Left

None.
