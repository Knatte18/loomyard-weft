---
round: 1
entries:
  - key: declared-placeholders-unreachable
    status: closed
    finding: F1
    reason: "Commit e5997938c deletes DeclaredPlaceholders from internal/tenting/tenting.go, gives readGrantsSections a standalone doc comment, and lists ForAgent alone in PATTERN-sole-parsers.md; a grep finds no remaining caller."
---
