Fixed `internal/shedrecipe.TestMultiLLMEntry_ConstructionFailures/IncludeThatIncludes`.

The test still expected a two-level include chain to be refused, which `bf10f5226` allows.
The subtest is renamed `IncludeNestedPastTheDepth`, nests a three-level chain and asserts the current refusal; the commit carries a `Loosened-Check` line.

`lym gate test --gate darn-write` passed afterwards. No failure was left.

Noticed, not changed: the check in `internal/seatengine/table.go` that reports "includes resolve one level deep" has a message that no longer matches the depth fragments nest.
