---
round: 1
focus:
  - "internal/sandboxhub/judge.go and table.go: does the permit admit exactly the orch role and numbered orch roles (orch, orch-N) of the listing hub, and no other strand of the prime (writer, reviewer, bouncer, other roles with orch-like prefixes)? Check the role-matching edge cases (prefix matches, empty or non-numeric suffix)."
  - "internal/sandboxhub: does the permit still reach only hubs the listing hub lists in creel.sandbox_hubs? Check that the orch path cannot defer on an unlisted hub, on its own hub, or on a hub listed by a different hub."
  - "internal/strandbroker/decide.go and decidesandbox.go: does the broker now admit an orch of the prime for drift defer only, and still refuse every other sandbox verb and every other prime strand? Compare the host path and the broker path for identical admission decisions."
  - "Scope against the answer key: the key asks for drift defer only. Check that the diff in sandboxcli, driftcli/amend.go and handler.go does not widen other verbs, and that nothing the key requires (host and broker) is missing."
  - "Tests in judge_test.go, sandboxhub_test.go and decide_test.go: do they cover the refusal cases (other prime strands, unlisted hub, numbered orch edge cases) as well as the new admission, and do they still assert what their names say?"
  - "Docs and PATTERN: do docs/overview.md, the doc.go files and pattern/PATTERN-strand-broker.md describe the new rule consistently with the code, and do comments follow the repository's comment convention?"
---

Seed focus for round 1, drawn from the operator decision in the record and the diff file list. No prior round exists.
