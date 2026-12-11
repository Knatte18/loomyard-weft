The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/autonomy-slack-knockoffs/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/reportengine.TestToldGeometryInvariant_AllowlistOnly:
internal/reportengine/seam_enforcement_test.go:51: internal/reportengine: stale import allowlist entry "github.com/Knatte18/loomyard/internal/slackengine" is imported by no production file; remove it

github.com/Knatte18/loomyard/internal/dobbyengine.TestToldGeometryInvariant_AllowlistOnly:
internal/dobbyengine/seam_enforcement_test.go:60: internal/dobbyengine imports outside its allowlist: operatorposts.go: github.com/Knatte18/loomyard/internal/creelengine
internal/dobbyengine/seam_enforcement_test.go:60: internal/dobbyengine imports outside its allowlist: waitreminder.go: github.com/Knatte18/loomyard/internal/creelengine

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
