---
round: 1
entries:
  - key: code-store-write-grants-and-tenter-bump-unbuilt
    status: closed
    finding: F1
    reason: "fa9961975 (after merge 5cd756874) bumps tenter to v0.6.0, removes the git-objects, git-refs and git-logs grants, rewrites both grants.yaml comments and adds both tests; the tier-1 TestAgentPolicy_ tests pass, the parity and tenter-driven ones included"
---
