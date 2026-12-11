---
round: 1
entries:
  - key: turnend-file-unreachable-from-area-tent
    status: closed
    finding: F1
    reason: "Commit c69d9bee7 makes slackengine.TurnEndPath use filepath.Dir(geom.ForwardingPath), the hub's own .lym/slack directory (hubgeom/slackgeom.go:151), not the area relay directory, and an area tent has write on HubRoot (areaengine/ruleset.go:63); the comments in geometry.go, slackcli/doc.go and _lym/landing/summary.md are reworded."
---
