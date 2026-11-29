Card 7 gate summary contradicted its own output.

The card gate printed "discovered 121 passed 118 failed 0 skipped 3 ... exit 0", while its stdout held no FAIL line and ended in PASS.
I took the exit code and the stdout as the truth and committed.
The batch gate's summary read "failed 0" and matched its output.
