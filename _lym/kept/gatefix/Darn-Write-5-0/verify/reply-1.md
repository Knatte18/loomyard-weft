Fixed both import-allowlist failures, in one commit (`fix: align import allowlists with the knock-off parser and creel-log scan imports`):

- `internal/reportengine/seam_enforcement_test.go`: removed the stale `internal/slackengine` entry. No production file in the package imports it any more, because the digest now calls the creelengine header parser.
- `internal/dobbyengine/seam_enforcement_test.go`: added `internal/creelengine`. `operatorposts.go` and `waitreminder.go` import it for the creel-log scan and the header parser.

`lym gate test --gate darn-write` passed: tier1 had 3920 passed, 0 failed, and tier0 had 179 passed, 0 failed.

Left: nothing. The worktree is clean.
