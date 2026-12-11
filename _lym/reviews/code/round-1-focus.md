---
round: 1
focus:
  - "internal/tenting/agentpolicy_test.go: does the comparison parse both files with tenter.ParsePolicy and compare semantically (comments ignored), and does it fail on any difference rather than a subset of fields?"
  - "internal/tenting/agentpolicy_test.go: is the tenter testdata located from the module cache at the version in go.mod (not a hardcoded version or path), and what happens when the module cache lacks it: a clear failure or a silent skip that would loosen the check?"
  - "internal/tenting/agentpolicy/grants.yaml and internal/tenting/tenting.go: is the policy only shipped as a template with no writer of _tenter/, as the decision record rules? Is the embed or reference in tenting.go consistent with that?"
  - "docs/overview.md: do the two added lines describe the template and the drift test accurately, and follow the repository's documentation and comment conventions?"
  - "Test economy and tests still checking what they say: does the test name and any comment match what it asserts, and is there any redundant or non-failing case?"
---

Seed focus for round 1, drawn from the single decision in the record (ship the lym-agent policy in the repo and compare it with tenter's testdata at the go.mod version). The diff touches four files: docs/overview.md, internal/tenting/agentpolicy/grants.yaml, internal/tenting/agentpolicy_test.go and internal/tenting/tenting.go.
