---
round: 1
focus:
  - "internal/tenting/grantssections.go createGoCaches and its call in forAgent (tenting.go): does every tented start path the record names, gate tier commands, drift steps and card verifies included, create both caches before tenter resolves grants? Settle the edges too: a value ExpandEnvSet leaves relative, a start resolved inside an outer tent, and a null or oddly typed env section that now reaches lym's parse before tenter's."
  - "grants.yaml env.keep drops GOCACHE and GOMODCACHE and env.set now fixes them: which lym code hands a tented command its own GOCACHE, GOMODCACHE, GOPATH or toolchain path (farm runner and farm listener, gaterun env, buildcache trim, gate slot env), or relies on the host's caches inside a session, and does it still work?"
  - "grants.yaml lym-state-* grants replace the grant on the whole state directory: enumerate every entry lym's code reads or writes under ~/.local/state/lym and settle which of those a tented session reads that no grant covers, or that may not exist yet at the start."
  - "internal/tenting/agentpolicy_credential_test.go: does its matching detect every grant form that would reach the credential directory (the old whole-state grant, a pattern in a non-final element, an absolute or placeholder path, a trailing slash, a grant of a non-path kind), and does its name and comment claim no more than it checks?"
  - "internal/autorunfiles/agentpolicy_test.go and docs/overview.md: autorunfiles.patterns match at any depth of a repository, while the policy entries name the worktree root. Do the test's name, its comment, the policy comments and the overview sentence state exactly the coverage that exists?"
  - "Claims in the changed text (grants.yaml comments, the doc comments of tenting.go and grantssections.go, export_test.go, docs/overview.md, commit messages): check each against the code and tenter v0.4.0, such as GOPROXY's `file://~/` being expanded, a missing path getting no rule, and what stays outside every grant."
---

Seeded from the commit list and the diff of 9128f0e55..HEAD against the decision record's Goal section; no plan artifact was named.
grants.yaml is held to tenter's test data by an existing test, so the focus is on how lym behaves under the mirrored policy rather than on the policy's own choices.
