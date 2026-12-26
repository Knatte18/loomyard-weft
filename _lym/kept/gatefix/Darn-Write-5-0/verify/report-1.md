The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/dev-build-spares-other-hubs/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/fabriccli.TestCommand_CloneFlow/ReconcileLeavesAMissingWarpBindingUnrecorded:
internal/fabriccli/cli_test.go:326: Execute(clone) of a dev build = 1; want 0
output: {"error":"refusing to bootstrap /srv/lf/pl2r/tmp/lym-1001/r211u/TestCommand_CloneFlow1533425495/001/clonecli-weft.git as a weft: its history carries neither .lym-anchor on weft:main or main-weft nor an empty tree — check the argument order, clone now takes \u003cweft-url\u003e [\u003cw...

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
