---
round: 1
focus:
  - "Finalize's tent halt (internal/landingshed/finalize_pr.go, finalize.go): trace every path in Finalize to a PushTask or a pull-request write, including the recorded-beam, merge-at-once, reopen and already-merged paths, and settle whether each reaches tentedHalt first. Also settle what a halt at mergeOnGitHub or the earlier reopen/close sites leaves behind (landing lock, records, parent-side steps already taken), and whether the host-shell `lym loom step --until-stop` rerun goes through from that state."
  - "The sentence 'A process inside a tent makes no GitHub write' (docs/overview.md, repeated in doc comments and commit messages): compare it with the GitHub writers the diff leaves unchanged (internal/landingshed/prreview.go, internal/beamcli/pr.go, internal/pairteardown/pullrequest.go) and settle whether the new text, the page's 'What tenting disables' list included, states what a tented run of each really does."
  - "docs/tenter-network.md, the github-api and github allow lists: check them against every call internal/pullrequest and internal/hubissues make, including the HTTP method and path each read uses (pullrequest/client.go has a GraphQL request) and against tenter's pattern matching for `*` and `**`."
  - "docs/tenter-network.md against D1: check each block entry, setup step, statement under 'The doc also states' and the Bound, one by one. Settle whether the page's present-tense claims about what lym does (filling `account_dir`, alerting the orch on spent budgets, anything reading `LYM_GITHUB_API_URL`) and the commands it names are true of the code at HEAD, given what the record says other tasks build."
  - "The tent mark in tests: LYM_TENTED is read from the process environment, and the block keeps `LYM_*`. Settle whether tests in selfreportcli, boardcli, loomcli and landingshed that reach tenting.Inside() give the same result when the test process itself inherits the mark."
  - "internal/boardcli/intake.go and contracts/stencils/beam/beam-template-intake.md: settle whether the tented refusal's placement against the other checks, the `close` payload it prints (shell and JSON usability for a long or multi-line reason) and the stencil's step wording agree for all three close cases."
  - "internal/tenternetdoc/tenternetdoc_test.go: settle whether the tests would fail if the block lost a deny_body selector, allowed a write or dropped a setting the acceptance criteria name, and whether the package follows the repository's test rules."
  - "Scope against the record's Delivers line: D1 is taken 'but the overview rows' yet docs/overview.md changes, so settle whether that edit belongs to this part. Check too whether the D10 note was filed in the `closed-area` project."
---

Seed focus for round 1, drawn from the decision record and a first read of the committed diff.
Each entry is a question to settle, not a finding.
