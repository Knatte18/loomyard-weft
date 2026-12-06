```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 and F2 change set for consistency with its surroundings.

No findings.

- `noTierDescription` has no remaining reference anywhere in the repository, so the F2 deletion left no dangling use.
- `measureCallStandIn` is used only at `seats.go:218`, and the new comment fits that use.
- `seats.go:195` says `gateTiersStandIn` is "the one a hub with no tier gives". That describes the `gate_tiers` value, not the measuring call, and this change did not touch it. It looks outside the F1 premise, so I'm not raising it.

Further tool calls:
1. `grep -rn "noTierDescription\|measureCallStandIn\|hub with no tier gives"` over the Go and Markdown files outside `_lym` and `.lym`. I used it to find twins of the two changed texts, which my context did not show.
