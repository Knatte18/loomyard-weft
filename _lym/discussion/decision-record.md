## Goal

```markdown
## What was seen

lym calls tenter's library function `Restrict` (`internal/areaengine/launcher_linux.go`), not tenter's CLI,
so tenter's mount, network namespace and config approval never apply on lym's path.

## The change (operator, 2026-12-10)

The first step toward lym running under tenter:
lym mounts tenter's CLI nearly verbatim as `lym tenter`, as `lym quarry` mounts quarry.

- Bump `github.com/Knatte18/tenter` in `go.mod` to `v0.2.0` (commit `fef73e1`).
  Its package `github.com/Knatte18/tenter/cli` exports the CLI as a mountable Cobra command, `cli.Command`;
  a verb's exit status comes back as `*cli.ExitError`, and only `cmd/tenter` calls `os.Exit`.
- Mount that command under lym's root as `tenter`, every verb and flag as tenter defines them;
  `lym tenter <verb>` behaves exactly as `tenter <verb>`, and lym adds no behaviour of its own,
  except mapping a `*cli.ExitError` to lym's exit status.
- No change yet to how lym starts its sessions: the area keeps calling `Restrict` until the wrap-once work in the note on `_tenter/` in Bolt.
  If `v0.2.0` changed `Restrict` or its config types, keep the area building and behaving as before.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
