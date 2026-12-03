```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the changed text agrees with every sibling card, decision, criterion and cross-reference it touches or depends on.

no findings

- **Card 18 and the overview's tests decision:** they now say the same thing, "backstops `hubDirectory.Startable`, takes no reaching test".
- **The `TestArea` card list:** the overview's "widened by cards 14 to 17, 21 and 23" matches the cards that name `TestArea`. Those are cards 14, 15, 16, 17, 21 and 23, and card 18 no longer does.
- **D3 in the decision record:** `_lym/discussion/decision-record.md:208` says "A hub without an area never starts an area hub's creel daemon; its outbound worker retries." That fits the backstop wording.
- **`nilLegal`:** cards 22 and 24 both now list it under Edit, each adding its own row (`ConfigDirs.OpenLayer` and `Land.InsideArea`). The two rows don't conflict, and validate-plan passed.
- **Card 22's ImpactSummary:** it still describes the opener seam correctly.

Tool calls:
1. Grepped the plan and `_lym` for `outbound worker`, `spawnDaemon`, `hubDirectory.Spawn`, the opener seam, `OpenLayer` and `nilLegal`, to find any twin text left unchanged. My context held only the cards the fixer read.
2. Grepped `_lym` outside the plan for the creel spawn claim, to check the decision record's D3 wording, which my context did not hold.

I created no throwaway repositories.
