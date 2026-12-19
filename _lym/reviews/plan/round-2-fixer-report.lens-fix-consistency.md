```yaml
lens: fix-consistency
outcome: reported
```

Task: check the card 15 edit for agreement with its surroundings (fix-consistency).

**LOW**: card 15, the new sentence "A deleted case that differs from another of its branch only in the `Detail` text it asserts gets its own row."

It does not match the list added above it, or the "get no row" sentence after it. The cases that carry distinct text also differ in input, not "only in the `Detail` text":

- The `path-missing` absent Edit path name comes from "Edit group absent, Create group ... absent" (`validate_test.go:1671-1689`).
- The remedy-absent cases `JoinedPathMissing` and `PathShapedRefGetsNoRemedy` (`validate_test.go:1590-1591`) differ in ref or files on disk.
- The `resign-not-member` text `a namespace self glyph` comes from a csharp target (`validate_test.go:1356`).

Read literally, these are "a second input reaching the same branch" and get no row. The list's requirement to assert their text then applies to no row. A wording such as "a deleted case that asserts `Detail` text no other row of its branch asserts gets its own row" would agree with both.

The rest of the change agrees with its surroundings. The list covers every `Detail` assertion in `validate_test.go`, and card 16, the overview's tier0 and line budgets and card 15's `ImpactSummary` need no matching change.

Tool calls: none.
