The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/second-language-setup/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/gatecli.TestGateRedFirst/ATierDirHoldingNoGoModuleIsRefused:
internal/gatecli/redfirst_integration_test.go:131: red-first error = "gate red-first: --base \"HEAD\" names no commit; way forward: pass the SHA of a commit the repository holds"; want it to contain "holds no go.mod naming a module inside the worktree"
internal/gatecli/redfirst_integration_test.go:131: red-first error = "gate red-first: --base \"HEAD\" names no commit; way forward: pass the SHA of a commit the repository holds"; want it to contain "declare tier0 or tier1 with its dir at the Go module's root"

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
