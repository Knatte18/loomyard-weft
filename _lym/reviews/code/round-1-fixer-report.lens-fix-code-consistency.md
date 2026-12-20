```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1, F2 and F4 fix change set.

Sets left unchecked: none (F3 is a `decision` finding, outside the fix).

no findings

Tool calls:
- grep `unitStartsOf|stepPeerRecord` (F1): confirms both callers use the new two-step shape and no doc names either; my context held only an earlier search of the old names.
- grep for prose on the farm server start condition (F2): covers docs and help text the review did not name; `doc.go` and the Long help already state the condition.
- grep for unit takeover promises (F4): the remaining mentions either concern the peer service or sit where the accepted-hub condition already applies.
- read `internal/machinecli/doc.go` lines 55-76: my context held only grep hits from it; lines 60-62 state the condition that lines 68-69 fall under.
