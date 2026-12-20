# Fixing the darn-write guard failure

The guard tier1 failure was a `go vet` error in the `tree-sitter-typescript` bindings (`_cgo_import.go:1:1: expected 'package', found 'EOF'`) on the farm machine `septim`, with no test started.
The same command on the same tree passed on the same machine, so no change in this worktree caused it; an empty generated cgo file there is the likely source.
