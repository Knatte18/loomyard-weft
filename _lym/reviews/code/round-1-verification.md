---
round: 1
entries:
  - key: headonorigin-repeats-tracking-ref-literal
    status: closed
    finding: F1
    reason: "commit 3ce6fd560 changes HeadOnOrigin in internal/fabricengine/warpforward.go:43 to IsAncestor(head, originRefPrefix+branch), the constant declared in replay.go:227; no literal remains."
---
