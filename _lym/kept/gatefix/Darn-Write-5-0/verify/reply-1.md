## Fixed

All the listed `TestOpenLaunch` subtests of `internal/shuttleengine/claudeengine` had one cause:
`e983b2493` wrapped the status line command in a cache read, and `checkOpenCreelFiles` still expected the bare command.
The check now asserts the whole wrapped command exactly, including the launch's cache path.
No assertion is loosened.

`lym gate test --gate darn-write` exited 0, and `lym loom lint-comments` is clean.
A comment-only commit followed the gate run; the package's tests passed again after it.

## Left

No listed failure is left.
