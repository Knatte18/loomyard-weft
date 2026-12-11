---
round: 2
focus:
  - "internal/tenting/tenting.go and pattern/PATTERN-sole-parsers.md: after the diff, is every function in tenting.go reachable from a main package, and does the sole-parsers background name only functions that exist and parse the grants file?"
  - "internal/reedengine/lifecycle.go resume loop and internal/reedengine/panememory.go settleUncappedPaneLocked: when a ScopeRequired strand's pane scope fails, do the strands after it still revive, and does the caller still learn of the refusal?"
  - "internal/shuttleengine/tenter.go reviveLine and RevivalWrap, internal/reedengine/lock.go SetRevival, and the SetRevival call sites in internal/battencli/wire.go, internal/reedcli/cli.go and internal/areacli/inside.go: on a revived start, does Strand.ScopeRequired follow the confinement resolved from the current policy?"
  - "internal/reedengine/doc.go around line 81 and the panememory_test.go refusal tests: does the doc paragraph read correctly, and do the tests avoid repeating one setup across separate functions?"
---
