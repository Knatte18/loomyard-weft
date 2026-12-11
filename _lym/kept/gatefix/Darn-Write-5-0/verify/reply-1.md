Fixed `TestUntilStop_EnvelopeCurrency`, subtest "a halt envelope is stale once the file reads running again".

The fresh loop writes its envelope before it removes its pid file, so the waiter can return, and the test check the pid file, in between.
The test now calls `w.exits.Wait()` before that check.
No assertion was loosened, and the product code is unchanged.

The failure did not reproduce in 300 isolated runs.
After the fix, `lym gate test --gate darn-write` passed with 0 failures.

Nothing is left over.
