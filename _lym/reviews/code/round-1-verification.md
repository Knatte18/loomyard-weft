---
round: 1
entries:
  - key: gated-fragment-self-run-reaches-tier3
    status: closed
    finding: F1
    reason: "447a7ac91 and 7a10d3927: gated fragment item 1 runs no tier3 test without the operator's leave asked through the parent, item 3's fallback likewise, and the header, stencils.go, GateFixed and DarnTable comments say so."
  - key: spec-test-pins-gated-fragment-prose
    status: open
    reason: "Maps to F2, which is not among the findings reported fixed: the fixer's report marks it deferred."
---
