verdict: approved

## Findings

- Non-blocking, 2a43823ad: `runUnderFileSizeLimit` is the same twelve lines in the four `*_linux_test.go` files of `internal/shedadapters`, `internal/shedarbiter`, `internal/sheddriver` and `internal/shedverbs`. It could live once in `internal/testkit/fsizekit`, which imports the standard library only either way. This is a tidy-up, not a defect, and does not hold the landing.
