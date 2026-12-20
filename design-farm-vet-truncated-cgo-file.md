# A farm tier2 run fails vet on a truncated cgo file of an untouched dependency

`farm-vet-truncated-cgo-file` · Task · bug, farm, gate · draft

Depends on: [`test-cut-cli-misc`](design-test-cut-cli-misc.md), [`farm-ram-root-from-memory`](design-farm-ram-root-from-memory.md), [`finalize-unrun-gate-escalation`](design-finalize-unrun-gate-escalation.md)

## What happened

On 2026-12-20 at 07:46Z, `lym gate test --tier tier2 --host farm ./internal/shedcli` from test-fold-shedcli ran on septim and exited 1 with no test binary started.
The log, `_bolt/.lym/gate/runs/20261220T074658Z-tier2-303682.log`, holds one error:
`vet: $WORK/b595/_cgo_import.go:1:1: expected 'package', found 'EOF'`, for `github.com/tree-sitter/tree-sitter-typescript/bindings/go`.
The change touched only `internal/shedcli` test files, and the same vet passes on Neve.

## Suspect

The farm's RAM-root caches were over their bound about half an hour earlier, and a live trim removes cache items while runs build.
A trim, or a full root, that cuts a cgo build output a running build still reads would leave this empty file.

## Wanted

Find what left the file empty, and make the farm either keep a build's inputs whole or report the run as a farm fault that a caller reruns, rather than a failed gate.