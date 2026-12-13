# Gate fix reply

Both listed failures are fixed in one commit.

- `TestCLIForm_EveryCommand`: the `lym board upsert` help was over the 2000-byte cap.
  I shortened the wording of several of its lines in `internal/boardcli/cli.go` and dropped no field or rule.
- `TestCLI/LabelsMapShapedPrintsFileOrderWithDescriptions`: the expected types list lacked the built-in `user` type.
  The test now expects it last, after the board's listed types.
  `LabelsListShapedPrintsNamesWithEmptyDescriptions` had the same expectation and is updated the same way, though the report did not list it.

`lym gate test --gate darn-write` passed, and `lym loom lint-comments` reports nothing.
No failures are left.
