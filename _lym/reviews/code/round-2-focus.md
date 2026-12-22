---
round: 2
focus:
  - "pattern/PATTERN-tent-exits.md, Network section, and its `Held by` line: does the text state what the shipped policy's `anthropic` route refuses through `deny_body` (internal/tenting/agentpolicy/grants.yaml, around line 507), claim nothing the policy does not refuse, and name a test that holds it?"
  - "internal/githubclient/transport.go, the ErrNoTentRoute text: can a reader follow its way forward with what the shipped policy and the current documents provide?"
  - "pattern/PATTERN-tent-exits.md, the GitHub writes rule and its `Held by` list: do the statements about the `github` and `github-api` routes match what the policies in the tree declare and what tests hold?"
  - "_lym/landing/summary.md: check each claim against the branch, namely what it says PATTERN-tent-exits.md loses, what it says was not run, the blast radius line (internal/sandboxhub, internal/machinesetup, internal/machinecli, internal/langtable), and whether it accounts for the test executable writes under syscall.ForkLock in internal/gaterun/prebuild_integration_test.go and internal/viewcli/header_linux_integration_test.go (commit 459652443)."
  - "Comments left beside the removal: does the package comment of internal/tenting/tenting.go, and the comment on docsLinkAllowlist in internal/lymcwd/docslink_test.go, describe the code and entries that are there now?"
---
