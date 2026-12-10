# Mount tenter CLI verbatim as lym tenter

`lym-tenter-verb` · Note · enhancement, cli, shuttle

## What was seen

lym calls tenter's library function `Restrict` (`internal/areaengine/launcher_linux.go`), not tenter's CLI,
so tenter's mount, network namespace and config approval never apply on lym's path.
tenter's CLI lives in its package main under `cmd/tenter`, on the standard library's `flag`, so lym cannot mount it.

## The change (operator, 2026-12-10)

The first step toward lym running under tenter:
lym mounts tenter's CLI nearly verbatim as `lym tenter`, as `lym quarry` mounts quarry.

- Bump `github.com/Knatte18/tenter` in `go.mod` to the release that exports its root command as a `*cobra.Command`.
- Mount that command under lym's root as `tenter`, every verb and flag as tenter defines them;
  `lym tenter <verb>` behaves exactly as `tenter <verb>`, and lym adds no behaviour of its own.
- No change yet to how lym starts its sessions: the area keeps calling `Restrict` until the wrap-once work in the note on `_tenter/` in Bolt.

## Waits on

A tenter release whose CLI is an importable Cobra command that works mounted under a parent binary,
requested of the tenter hub on 2026-12-10, built there as `tenter-cobra-cli`.

## Operator decision (2026-12-10)

When ten:orch posts that release's tag, the orch promotes this note to a darn task with profile `light`, naming the tag in its body,
and releases it without asking the operator.
