---
round: 1
focus:
  - "go.mod and go.sum: does the tenter requirement land on v0.13.0 (the decision record's final ruling), not v0.12.0, and do the go.sum hashes and any docs naming the version agree with it?"
  - "internal/tenting/tenting.go and tenting_test.go (large deletions): was each removed grant or workaround made needless by the private /tmp and home, and does any removal drop behaviour still needed, such as the MSBuild worker-node pipe /tmp grant, nested starts, or TMPDIR handling?"
  - "internal/tenting/agentpolicy/grants.yaml and the agentpolicy tests: do the grant changes match tenter's new API and fixture semantics (private tmp/home, read_only entries, ~/.nuget/packages read-only), and do the edited tests still check what they say rather than being loosened?"
  - "internal/shuttleengine (tenter.go, tentaccount.go, doc.go) and internal/sandboxhub/runner.go: is every call site broken by the tenter API change adapted, and do the doc comments match the new code and the repository's comment conventions?"
  - "docs/overview.md, docs/tenter-network.md and pattern/PATTERN-lym-files.md: do the doc and pattern edits agree with the code, and does any declared PATTERN change land fully?"
  - "Commit messages: do they state departures from the answer key, such as the switch from v0.12.0 to v0.13.0, accurately?"
---

Seed focus for round 1, drawn from the decision record and the diff stat.
