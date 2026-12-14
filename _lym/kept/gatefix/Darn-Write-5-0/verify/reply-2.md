Both listed failures are fixed and committed, and `lym gate test --gate darn-guards` passes.
`lym gate test --gate darn-write` still fails on two subtests that the report does not list.

## Fixed

- `TestCLIForm_EveryCommand`:
  removed the audience annotation from the `gate farm throttle` group,
  and spelled the placeholder `[<farm-machine>]` in the `on` and `off` Use strings and in `docs/overview.md`.
  The decision record writes `[<farm machine>]`; the CLI form allows no space in an argument token.
  Without the annotation the command index shows `throttle` in group form, with no leaf line for the bare status call.
- `TestDaemonWakeups_UnboundedWaitsStayAboveTheFloor`:
  added `internal/gatecli/farmthrottle.go` to `unboundedWaitFiles`.
  Its ticker takes the chooser's period, one second in production.
  `pattern/PATTERN-daemon-wakeups.md` lists the unbounded waits and does not name this one;
  I left it, as a PATTERN change is not mine to make.

## Left

Both are in `cmd/lym` `TestCLITree_EveryCommand` and predate my commit, which changed neither the bare call nor the argument check.

- `gate_farm_throttle/bare`: the bare call prints the throttle status, and the test requires a group's bare call to list `on` and `off`.
  The decision record says the bare verb prints the status,
  so clearing this takes either a change to the test's assertion or a different command shape, such as a `status` leaf.
- `gate_farm_throttle/bogus`: `Args: cobra.NoArgs` in `internal/gatecli/farmthrottle.go` answers `unknown command`,
  and the test requires `unknown subcommand`.
  An argument check that words the error that way would clear it with no decision involved.
