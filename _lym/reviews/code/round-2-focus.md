---
round: 2
focus:
  - "internal/tenting/tenting.go forAgent: when Inside() is true, does the value filled for the login_file placeholder name a regular file that exists inside the session (tenter v0.13.0 refuses a kind: file value that does not resolve), and is that file created in the same lymtemp session directory the empty account directory uses? Does internal/tenting/agentpolicy_hub_linux_test.go TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount use the production account shape again, with its LoginFile outside every grant?"
  - "internal/tenting/tenting.go forAgent: when a hub's approved _tenter/grants.yaml still declares the removed tmpdir placeholder, does forAgent refuse with an error naming the grants file, the placeholder and the outdated-policy way forward, as it does for account_dir without login_file? Does TestForAgent in internal/tenting/tenting_test.go have a row for it?"
  - "docs/research/tent-grants-by-tool-query.md preamble and the docs/research/README.md entry for it: do both name what this change took from the study (tenter v0.13.0's private /tmp and home in the shipped agent policy, the nested start's temp dir under the session's /tmp, the read-only ~/.nuget/packages grant), keep status open, and leave the report body unchanged?"
  - "_lym/landing/summary.md Door line: the change alters the shipped policy format that hubs copy into _tenter/ and tenter reads, and a revert does not restore a hub's recopied policy; does the Door line say one-way?"
---

Round 2 focuses on the four places round 1 raised. Each entry restates the sites it depends on.
