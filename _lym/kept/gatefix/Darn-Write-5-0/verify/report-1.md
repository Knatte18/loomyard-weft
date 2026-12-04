The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/farm-build-once-per-call/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/fslink.TestFslinkOnly_NoRawLinkCalls:
internal/fslink/linkcalls_enforcement_test.go:106: `PATTERN-lym-files` violated:
internal/farmserve/buildstore.go:125: os.Symlink outside internal/fslink; create the link through fslink.CreateDirLink

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
