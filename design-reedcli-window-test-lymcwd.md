# reedcli window test uses lymcwd.Getwd, not os.Getwd

`reedcli-window-test-lymcwd` · Note · bug, reed, termwindow

Depends on: [`kde-window-placement-build`](design-kde-window-placement-build.md)

## Seen

In the run of `kde-window-placement-build`, Code-Review round 2 finding F30:
the new relative-directory row in `internal/reedcli/window_test.go` calls raw `os.Getwd`, which `PATTERN-cwd-resolution` bans outside `lymcwd`.
The guard test scans production files only, so it does not catch it.

## Idea

Use `lymcwd.Getwd()` there and drop the `os` import if nothing else needs it.
Widening the guard to test files is a separate question.