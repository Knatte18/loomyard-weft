---
round: 2
focus:
  - "Does the preamble `outcome` of docs/research/area-trial-sandboxes-round-3.md, and that study's `Outcome:` entry in docs/research/README.md, record what this change does about the study's finding that `lym drift defer` is refused to every caller but the run's own orch and the operator's shell, as PATTERN-research-preamble requires, and do the two agree with each other and with the code?"
  - "Do the statements of who may use a listed sandbox hub match the code: the comment above `sandbox_hubs:` in internal/creelconfig/template.yaml, internal/strandbroker/doc.go, pattern/PATTERN-strand-broker.md and internal/sandboxhub/doc.go?"
  - "Are the doc comments of `permits` and `mayWrite` in internal/sandboxhub/sandboxhub.go correct and readable to a reader who knows no other named symbol?"
  - "In internal/strandbroker/decidesandbox.go, which refusal rule does a sandbox request with no sandbox field get from an orchestrator and from any other caller, and is any change there covered without weakening an existing test?"
---

Each entry names a site and a question; none limits what else the round may look at.
