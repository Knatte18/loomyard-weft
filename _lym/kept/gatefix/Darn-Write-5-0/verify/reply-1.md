Fixed `TestHandoff/ASecondStartJoinsItsPairingToTheRunningServerAndExitsLeavingItsLiveRun` (`internal/farmserve`).

Cause: a lease's tree path is the path the run sees in its own mount view.
The server keeps the run's directory under `peers/<peer>/` in the RAM root, so the test's stat through the server's `/proc/<pid>/root` found nothing.
The test now stats the server-side path and still asserts that the live run's directory is kept.
No product code changed.

Committed as `fix: look for a live run's directory where the server keeps its peer's runs`.
`TestHandoff` and `lym gate test --gate darn-write` both exit 0.
The gate skipped `TestNextestJUnitContract` because `cargo` is not on PATH.

Nothing was left unfixed.
