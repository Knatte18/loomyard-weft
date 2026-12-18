---
round: 1
entries:
  - key: inprocess-pass-rewrites-process-pause-gate-slug
    status: open
    reason: "Maps to F1: ac112f981 stops an in-process pass calling SetGateSlug (inprocess.go setGateSlug, wire.go:956), but the pass gets no gate slug of its own, its network calls still wait and mark in flight under the one installed gate's Geometry.Slug (hold.go Network, markInFlight), so a pause of that run does not hold its pass, and the two-slugs test row is absent."
---
