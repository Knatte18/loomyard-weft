---
round: 1
entries:
  - key: readonly-session-allows-quarry-move
    status: closed
    finding: F1
    reason: "4b3cb2879 limits lymReadOnlyAllowed quarry in internal/shellguard/readonly.go to expand, glyphs, probe, resolve and toc, so move is refused; it rewords the map comment and adds the quarry_resolve and quarry_move rows to rows_integration_test.go"
---
