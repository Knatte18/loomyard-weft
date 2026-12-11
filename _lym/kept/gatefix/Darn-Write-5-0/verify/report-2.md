The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/circling-decision-torn-wedge/.lym/verify/verify-4.log

Failures:

github.com/Knatte18/loomyard/internal/fslink.TestFslinkOnly_NoRawLinkCalls:
internal/fslink/linkcalls_enforcement_test.go:108: `PATTERN-lym-files` violated:
internal/shedadapters/circling.go:213: os.Link outside internal/fslink; create the link through fslink.CreateDirLink

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
