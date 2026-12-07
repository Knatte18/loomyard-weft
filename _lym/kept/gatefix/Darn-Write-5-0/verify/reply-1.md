Fixed `TestFarmRunOfAPythonFixtureReadsTheJUnitFileTheFarmReturns`.

Cause: the test globbed the farm's RAM root from its own mount namespace, but the tmpfs is mounted in the farm server's, so the wheel directory looked empty.
It now reads it through `/proc/<server pid>/root`, as the .NET farm test does.
The assertion is unchanged and no product code changed.

`lym gate test --gate darn-write` passes (tier1 and guard tier0), and `lym loom lint-comments` is clean.
No failures left.
