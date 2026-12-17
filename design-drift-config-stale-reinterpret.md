# A drift config left holding {skip_file} halts Preflight after a reinterpretation

`drift-config-stale-reinterpret` · Task · bug, drift, reconcile, config · running · Code-Burler-Review

## Seen

Found in the third tenter trial (`docs/research/area-trial-sandboxes-round-3.md`).
The `drift.capture` and `drift.compare` commands of the C# hub still held `--skip-file {skip_file}`,
which drift no longer renders, so Preflight halted.
The repair is a hub-wide config write, which only the hub's prime or a sandbox writer can make.

## What to build

A hub whose drift commands hold the retired `{skip_file}` placeholder is repaired by lym's own reconcile
after the binary change, as a registered reinterpretation (`internal/hubreconcile/reinterpret.go`),
and the hub's orch is told what was rewritten.
A command whose use of the placeholder cannot be removed safely is flagged to the orch and left as it is.
The refusal of `internal/driftengine` stays for a command that still holds the placeholder.
