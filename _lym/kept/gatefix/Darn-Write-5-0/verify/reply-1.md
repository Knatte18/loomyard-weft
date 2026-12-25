Fixed: `TestALeaseThatWaitsForAProvisionHeldByAnUpdateIsRefusedOnceTheServerEnds` (`lymnet/farmserve`).
It panicked with a nil pointer in `admit`, which now reads the server's clock to size the pool,
and the test fixture `connectionOn` set no clock. `Run` already defaults it, so only the fixture changed.
Committed as `fix: give the test connection a clock, which pool sizing now reads`.

`lym gate test ./lymnet/farmserve` and `lym gate test --gate darn-write` pass. Nothing was left.
The darn-write gate lints no comments; the fix adds or changes none.
