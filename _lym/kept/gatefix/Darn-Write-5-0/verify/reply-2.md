# Gate fix

Fixed:

- `TestCLIForm_EveryCommand`: the `lym loom pusher` long help was over the byte cap.
  I removed its sentence on a failed or deferred rescue, which `internal/loomcli/doc.go` already states.
- `TestTreeSitterLink_OnlyAllowedTestBinariesLinkIt` (`beamcli`, `boardcli`, `boardtest`, `machinecli`):
  `internal/beamcli` imported `internal/loomcli` to host the dobby's pushers.
  It now takes the host through `beamcli.InstallPusherHost`, which the root command in `cmd/lym/main.go` installs.
  The allowed list is unchanged.
  A test binary still hosts no pusher, since the root installs nothing there.

Left: nothing.

Checks: `darn-guards` passes on the final tree and the comment lint is clean.
`darn-write` passed on the first fix commit; the later commit only rewraps comments, and I did not run it again.
