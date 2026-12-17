# Card 8 — module-watch

**Create:**
- `lymnet/internal/watch#Event`
- `lymnet/internal/watch#Watcher`
- `lymnet/internal/watch#Watch`
- `lymnet/internal/watch#Watcher.Events`
- `lymnet/internal/watch#Watcher.Close`
- `lymnet/internal/watch#Watcher.forward`
- `lymnet/internal/watch#operationName`
- `lymnet/internal/watch_test#TestMain`
- `lymnet/internal/watch_test#TestWatchDeliversTheNamedEntriesUntilClosed`

**Edit:**
- `lymnet/go.mod`
- `lymnet/go.sum`

**Uses:**
- `internal/fswatch/fswatch.go`

**After:**
- `4-module-test-main`

**Intent:** Package `watch` is the module's owner of file watches, with `internal/fswatch`'s contract,
over `github.com/fsnotify/fsnotify` at the version the root `go.mod` requires.
The one `go get` names `golang.org/x/sys` at the root's version too, since fsnotify's own `go.mod` asks for a lower one.

A watch of a directory delivers one event per create, write, rename or remove of a named entry, or of any entry when none is named.
A failure to open returns the error, so a caller falls back to polling.
`Close` closes the event channel, may be called twice, and returns only once the forwarding goroutine has ended.
An error fsnotify reports while watching is dropped: the caller's own polling covers a lost event, and the package comment says so.

The test is `tier0` and adds under 1 second to one `tier0` run.
It writes an unnamed and then a named entry and waits, under a one-minute deadline, for an event that carries the named one;
it asserts that a missing directory is an error and that a second `Close` returns with the channel closed.

Its first caller is the farm layer's part.

**ImpactSummary:** The module gains fsnotify at lym's version; nothing calls the package yet.
