---
round: 2
focus:
  - "internal/reportengine/landed_test.go, TestListLanded table: does a row exist where a one-slug listing (joinSlug set) must leave a time-joined run unmapped because another slug's window also claims the same landing, and does it fail if `mayClaim` in `internal/reportengine/landings.go` always returns false or the second claim loop of `joinTime` is dropped?"
  - "internal/reportengine/landed.go joinSlug doc, internal/reportengine/doc.go and the Options.joinOnly doc in internal/reportengine/report.go: does each claim about agreement with a listing of every slug, or about which landings keep the kind of no labels, match what `joinTime`, `earliestLanding` and `assemble` in landings.go do, including a bounded parent walk that cuts off another slug's earlier landing?"
---

Targets the places a round-1 fix would touch: the added test row and the reworded doc text.
