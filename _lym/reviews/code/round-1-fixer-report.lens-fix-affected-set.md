```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the round's fix (did each set-premised finding get every member covered).

**Findings left unchecked:** none. I checked F1 to F7 where each has a set premise.

**Findings**

- **LOW.** Changed text: the F3 fix, `TestFlow_Place/AnEntryAnotherHubWritesBeforeTheLockedQueryCounts` in `internal/kwinplace/flow_test.go`.
  - **Summary:** the new row pins the read position for placement only, not for retile or regrid.
  - **Evidence:** F3's premise is that other hubs' places are read "at each locked query", and `_lym/landing/summary.md` states the same as a design decision for placement, retile and regrid. `readOtherPlaces` has three call sites: `flow.go:333`, `retile.go:156` and `watch.go:121`.
  - **Gap:** the `TestFlow_Retile` and `TestFlow_Regrid` other-hub rows seed the second hub before the call. By inspection (not run), moving either of those two reads ahead of the lock would still pass them.

The other sets are covered:
- **F1:** the branch's test diff has no other hand-written record of another module.
- **F2:** `OtherBoltDirs` has two production setters in `reedcli`, and both are now asserted.
- **F4 and F5:** I found no other doc sentence with the old undercount or "keep their zones" claim.
- **F6:** each of the three flow rows matches the new summary wording on zone order.
- **F7:** both fallback branches have a test.

**Tool calls** (3 of 6):
1. Grep for `readOtherPlaces`, `OtherBoltDirs` and `OtherHubs` in non-test Go files: my context lacked a complete list of sites.
2. Grep for zone and grid claims in Go docs, `docs/overview.md` and the summary: my context had only the sentences already known.
3. Branch test diff scan for hand-written records, plus the `retile.go` lines around its read: my context lacked the branch test diff and that part of `retile.go`.
