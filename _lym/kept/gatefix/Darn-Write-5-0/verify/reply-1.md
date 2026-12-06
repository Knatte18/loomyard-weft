Fixed all four listed failures in one commit; `lym gate test --gate darn-write` now passes (tier1, 0 failed).

- `gateslot.TestConfig_LanguageRowReads/python`: the row now names `python-checkout`, so the test expects `langtable.RedFirstPythonCheckout` and its comment says so.
- `pythonimpact.TestChangedTests` (`AFunctionDefinedTwiceCountsOnceWithItsLastDefinition`, `AChangedDecoratorChangesItsTest`, `AChangedBodyChangesItsTest`): the tokenizer gave every number an empty text, so a changed number (`1 + 1` to `1 + 2`, `[1, 2]` to `[1, 3]`) left a test's tokens equal.
  `tokenize` in `internal/pythonimpact/lex.go` now keeps the number literal as its text, and the `tokenOther` comment says so.

Nothing was left unfixed. The lint of comments was not run by the gate call; the edited comments are one-line changes.
