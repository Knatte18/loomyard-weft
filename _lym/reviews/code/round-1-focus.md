---
round: 1
focus:
  - "Done-when 'no code run of lym can enter a tent': trace every path that runs worktree code (gate tier and build steps, red-first, card-verify and Verify lines, drift capture and compare, hardener dev deploy, rename and format checks, unused-imports, webster's raw Verify, verify fixer) down to its process start, and settle whether any still reaches a tenting wrap, probe or grant."
  - "Delete-only rule, 'the command, environment, limits and output it has today with tenting off': compare each rewired run site's old tenting-off branch with the new code, including env order and overrides, git-shim stripping, GOFLAGS and slot variables (gateslot.HolderVars is gone), build-server switches, process limits and kill handling, and error and log text (internal/gaterun, internal/gatecli, internal/languageconfig, internal/driftengine, internal/hardencli, internal/sourceformat, internal/unusedimports)."
  - "Kept protections: check what docs/research/llm-code-run-unconfined.md lists as protecting without a tent, GOTOOLCHAIN=local and -mod=readonly included, against the removed code, and settle whether each still applies at every run site that had it."
  - "Scope on internal/langtable/tent.go and internal/languageconfig, which the Goal names: tent.go is unchanged by the diff. Settle for each of Tent.Settings, Tent.Restore and RowTentSettings whether it serves only the removed code-run wrap or also an LLM session or machine restore-bytes use."
  - "Leftovers in internal/tenting and its callers: settle whether any exported or unexported symbol, parameter, policy grant in agentpolicy/grants.yaml, error sentinel or test helper is now unused or serves only the code-run wrap, and conversely whether anything deleted still had a user (hubgeom, shuttleengine tenter.go and tentaccount.go, envkit)."
  - "Config keys: settle whether any key served only the code-run wrap and, if so, is retired so a hub that still sets it loads; read the rewritten `tenting` text in internal/shuttleengine/template.yaml against what `true` and `shim` still do."
  - "Descriptions of the removed part: search docs (docs/overview.md, docs/tenter-network.md, docs/languages.md), pattern/, contracts/stencils, doc.go and code comments and cobra help for passages still saying a code run is tented, checked or refused, and for passages this diff edited or removed that still described a surviving LLM-session behaviour."
  - "Tests: for deleted and rewritten tests (shuttleengine/tenter_test.go, tenting_test.go, agentpolicy_hub_linux_test.go, gatecli, cardverify, driftengine, hardencli), settle whether coverage of surviving behaviour went with them, and whether any new or edited test only asserts that something is gone."
---

Seeded from the decision record and a skim of the two commits' stat and parts of the diff.
The diff is mostly deletion, so the risk lies in what each run site does now, what survived that should not have, and what was deleted that something else still needed.
