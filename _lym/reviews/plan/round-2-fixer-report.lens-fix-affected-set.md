```yaml
lens: fix-affected-set
outcome: reported
```

fix-affected-set: re-searching each set-based finding's sites to confirm the fix covers every one.

Findings I left unchecked: none.

F12's set is every place in the plan cards that names the relay's drop conditions: the `expired` and `aged` events, and matching on creel's not-yours or no-longer-in-the-pool refusals. I searched all of `_lym/plan/0*.md` and the one hit is the new sentence at `09-autonomy-module.md:85`. No other card or the overview still names the old conditions, and card 4's `eventFellBack` sentence now gives the record's ID.

no findings

Tool calls:
- grep of the plan cards for the drop-condition terms. My context held only cards 4 and 9, not the overview or the other cards.

No throwaway repositories created.
