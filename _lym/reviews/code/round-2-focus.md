---
round: 2
focus:
  - "internal/loomcli/wiring.go, where wire() resolves webster.batch_profile and where the Preflight batcher closure resolves both implementers' profiles and reads weaver.yaml: for each fault (a profile name naming no profile, a retired batcher.active key, a weaver.yaml or webster.yaml that does not load), which loom verbs and which runs does it refuse, does the message name the file actually at fault, and does it name one way forward, once?"
  - "internal/preflightshed/preflight.go batchifierWayForward and internal/batcher/config.go: where do the module names in the rendered webster.batch_profile and weaver.batch_profile key names come from, and does any production site still render them from a literal (PATTERN-config-key-names, PATTERN-code-conventions)?"
  - "Tests in internal/loomcli, internal/preflightshed, internal/configreg, internal/batcher, internal/loomshed and internal/webstercli: would each fail if the batcher module's registration, the configured batch_profile at a wiring site, or a refusal's way-forward text were wrong, with expected values stated independently of the code under test?"
---

The entries follow the areas where the batch profile is resolved, refused and tested.
