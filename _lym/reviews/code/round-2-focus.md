---
round: 2
focus:
  - "internal/beamcli/ownerarchive_integration_test.go: can the test fail when the prime's archive also tags beam b, and when beam b's archive also tags a pair of the prime (r or root)? Owner archive tag names depend only on slug and tip, so settle whether an extra tag can hide behind one already pushed to the same code origin."
  - "Other folded tests in internal/loomcli, internal/pairteardown and internal/beamcli that run several operations over one shared hub copy: does state left by an earlier step let a later assertion pass even when its rule is broken?"
  - "docs/research/test-git-call-sources.md preamble outcome and its entry in docs/research/README.md: does the diff record this change in both, as PATTERN-research-preamble asks, with figures matching _lym/landing/summary.md, and with status and the outcome's opening word consistent between them?"
  - "_lym/landing/summary.md against the goal's first change point, a per-package list of tier1 git processes grouped by subcommand and by caller: is it delivered, or dropped by an added entry of the decision record?"
  - "_lym/landing/summary.md: do its pair counts and its statement of when the internal/beamcli after figure was taken agree with the test code and the commit order (06b9318e0, 439897ad1, 44b6fcb89, 578ad1e5b)?"
---

Each entry names a place and a question to settle from the current diff.
