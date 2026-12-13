The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/agents-never-write-autorun-files/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/landingshed.TestToldGeometryInvariant_AllowlistOnly:
internal/landingshed/seam_enforcement_test.go:54: internal/landingshed imports outside its allowlist: autorun.go: github.com/Knatte18/loomyard/internal/autorunfiles
internal/landingshed/seam_enforcement_test.go:54: internal/landingshed imports outside its allowlist: autorun.go: github.com/Knatte18/loomyard/internal/state

github.com/Knatte18/loomyard/internal/loomcli.TestWire_EverySeamFilled:
internal/loomcli/wiring_seams_test.go:251: c.env.Landing.AutorunApproval is nil after wire(); fill it or list it in intentionallyNil with a reason

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
