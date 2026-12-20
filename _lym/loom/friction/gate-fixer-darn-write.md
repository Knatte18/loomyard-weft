# Fixing the darn-write gate failure

The only failure was a Go compiler panic in `go vet` on the farm machine septim, at `internal/tenting/sockets.go:49:6`, in a file the change does not touch.
The same gate passes with `--host local`, so there was no source to fix, and a rerun on the farm costs several minutes of slot wait to reach the same panic.
