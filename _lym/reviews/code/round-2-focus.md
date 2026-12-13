---
round: 2
focus:
  - "The shipped agent policy (internal/tenting/agentpolicy/grants.yaml) sets GOCACHE and GOMODCACHE under ~/.cache/lym-agent/ and no longer grants ~/.cache/go-build. Does every engine default, fixture and doc under internal/ and docs/ that names a Go cache path or a writable root agree with that, including the Codex default writable_roots in internal/shuttleengine/codexengine/template.yaml and its expected value in internal/shuttleengine/codexengine/prepare_test.go?"
  - "Do the env blocks that docs tell an operator to merge into the shipped policy, such as the one in docs/tenter-network.md, combine with the env section of internal/tenting/agentpolicy/grants.yaml into a policy tenter accepts, given that it refuses a name a section both keeps and sets?"
  - "Do the statements about which autorun files stay read-only, in internal/autorunfiles/agentpolicy_test.go and docs/overview.md, match what the policy entries grant, given that the patterns in internal/autorunfiles/autorunfiles.go match at any depth of a repository?"
  - "In internal/tenting/agentpolicy_credential_test.go, which grant forms reaching the credential directory does TestAgentPolicy_GrantsNoPathToTheCredentialDirectory reject, and does its doc comment claim no more than that?"
  - "Does the internal/tenting/ line in the package tree of docs/overview.md agree with the package doc about what the package does, including creating the Go caches the policy's env names?"
---

Each entry names a place and a question; the reviewer judges severity and outcome.
