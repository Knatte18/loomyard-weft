```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: I checked whether the edits to cards 1 and 8 still agree with the overview, the other cards and each other.

No findings.

- Card 1's `Custom` list covers every source file its Intent names, plus `rig_test.go` and the figures draft.
- No other card's `Uses`, `Edit`, `Delete` or `Move` entry names a member that card 1 moves. Card 8 was the only one that depended on those refs, and its new `After: 1-gatecli-rig` keeps the order.
- The overview's card 1 statements (count kept, at most +40 lines) and card 14's reliance on card 1's figures still hold.

Tool calls made (1 of 6): an `awk` listing of the targets, `Uses` and `After` blocks of cards 2–7 and 9–14, because my context held only cards 1 and 8. No throwaway repository was created.
