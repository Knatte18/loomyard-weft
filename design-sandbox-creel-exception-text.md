# Name the creel exception in the hub-write refusal and the overview

`sandbox-creel-exception-text` · Task · enhancement, config, docs · draft

Depends on: [`keep-warm-cap-test-seam`](design-keep-warm-cap-test-seam.md)

## Seen

Since 7506da0d2 a write that passes only through the sandbox permit is refused for a hub's `creel` module.
`hubWriteRefusal` in `internal/configcli/hubwide.go` still suggests listing the hub in `creel.sandbox_hubs` when the module written is `creel`,
where listing it would not permit the write.
The `internal/sandboxhub/` row of the source tree in `docs/overview.md` describes the permit without the `creel` exception.

## Idea

Leave the sandbox suggestion out of the refusal when the module is `creel`, and name the exception in the overview's row.
