The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/webster-card-target-read-cost/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/fslink.TestFslinkOnly_NoRawLinkCalls:
internal/fslink/linkcalls_enforcement_test.go:107: `PATTERN-lym-files` violated:
docs/research/platform/account-dir-trials/grants/main.go:220: os.Symlink outside internal/fslink; create the link through fslink.CreateDirLink
docs/research/platform/account-dir-trials/grants/main.go:363: os.Link outside internal/fslink; create the link through fslink.CreateDirLink
docs/research/platform/account-dir-trials/session/main.go:1256: os.Symlink outside internal/fslink; create the link through fslink.CreateDirLink

github.com/Knatte18/loomyard/internal/lymcwd.TestEnforcement/tree-scan:
internal/lymcwd/enforcement_test.go:163: found banned tokens in files: [docs/research/platform/account-dir-trials/grants/main.go docs/research/platform/account-dir-trials/session/main.go]

gate test: failed runs: guard tier0 (exit 1); the exit code is guard tier0's
