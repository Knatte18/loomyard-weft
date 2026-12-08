# Gate fix reply

Fixed `internal/battencli.TestRunCmd_HeldRunLockRefusesNamingTheLockPath/a_batten_driver_holds_the_driver_lock`.
Commit df1921636 made a held batten driver lock refuse with `dobbyengine.PassExitDriverLive` (82) on purpose, but the test still expected exit 1 for every row.
The table now carries an expected exit code for each row: 1 for both run-lock rows and `PassExitDriverLive` for the driver-lock row.
No assertion is loosened.

`lym gate test --gate darn-write` passes: tier1 ran 3475 tests with 0 failures, and guard tier0 ran 206 with 0 failures.
No failures were left.
