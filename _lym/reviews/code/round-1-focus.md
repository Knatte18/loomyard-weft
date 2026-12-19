---
round: 1
focus:
  - "internal/tenting/agentpolicy/grants.yaml, the new header bullet and the comment on network.local_tcp: do the claims hold against tenter v0.13.1's source in the module cache (only the session's own lo opens, host loopback stays unreachable, allow is refused without the namespaces layer on every start path)?"
  - "Every consumer of the shipped agent policy (internal/tenting and its callers, including any path that derives, merges or overrides the policy, or starts with fewer layers or nested): can any of them run with local_tcp: allow and no private network namespace, or share that namespace with something the session should not reach?"
  - "Text elsewhere that relies on the Landlock TCP layer or on local TCP being denied (the rest of grants.yaml, docs/, including the prose around the YAML in docs/tenter-network.md, code comments, PATTERNS files), also where it does not name local_tcp: is any of it now wrong?"
  - "go.mod and go.sum move to tenter v0.13.1: does that version differ from v0.13.0 only as the decision record says, and does anything in this repository that names or depends on the tenter version still agree with it?"
---

Seed focus from the committed diff (one commit, five files) and the decision record. Each entry is a question to settle, not a finding.
