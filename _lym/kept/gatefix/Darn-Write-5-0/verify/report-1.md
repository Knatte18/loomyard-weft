The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/tent-prime-claude-settings-read/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/tenting.TestAgentPolicy_ATaskSessionReadsTheHubAndWritesNoOtherWorktree:
internal/tenting/agentpolicy_hub_linux_test.go:28: hubforge: template ".+" failed to build: NewHub: CloneAndWire: initialise unborn weft primary branch "main-weft": gitrepo: git commit --allow-empty: git commit --allow-empty -m "fabric clone: initialise weft primary branch main-weft": exit 128: ...
*** Please tell me who you are.
Run
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
to set your account's default identity.
Omit --global to set the identity only in this repository.
fatal: empty ident name (for <lymfarm@Septim.localdomain>) not allowed

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
