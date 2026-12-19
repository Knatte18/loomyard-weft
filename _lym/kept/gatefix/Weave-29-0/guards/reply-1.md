# Guard fix reply

Fixed:

- `cmd/lym.TestTierTags_OneTierPerTestFile`: `internal/shuttleengine/limitrule_test.go` `TestLimitRules` now opens with `tiergate.Require(t, 0)`.
  It is a pure table test over in-memory facts, the same tier as its sibling `turnendrule_test.go`.
  The file also gained the file-level header its siblings carry.
  Commit `bc50b9672` (`fix: open TestLimitRules with its tier-0 call`).

`lym gate test --gate darn-guards` passes after the fix: guard tier0 111/111, guard tier1 3/3.
`lym loom lint-comments` against the report's base reports ok.

Left: none.
