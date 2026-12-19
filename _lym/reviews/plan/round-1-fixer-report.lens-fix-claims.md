```yaml
lens: fix-claims
outcome: reported
```

Task: I checked every claim about the code that the fix added or rewrote against the code at HEAD (the fix-claims lens).

**LOW**: card 18, the new `loop.go` line-budget sentence ("`isConditionReason`, which only the judgement reads and which moves to `steprules.go`").
- After the move, its caller is still in `loop.go`, not in the judgement.
- `childFacts` carries "whether it paused on a condition reason", so `stepUntilStop` must call `isConditionReason` while filling the facts. `decideChildStop` only receives the resulting bool.
- Today's sole caller is `internal/shedverbs/loop.go:517`, inside `stepUntilStop`.
- The move and the line saving still work. Only the stated reason is inaccurate.

The other added or rewritten claims hold.

Tool calls:
- One grep read `rerouteStuck`'s doc comment in `reroute.go` and counted the `tier1` markers in `redfirstgate_test.go`, because my context showed neither in full.
