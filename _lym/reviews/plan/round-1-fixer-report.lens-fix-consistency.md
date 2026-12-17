```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the round-1 plan fix against its surrounding cards and cross-references.

1. **MEDIUM**: card 21, new paragraph, "`grep -rn 'scankit.Walk(t, scankit.Options{' ... | grep -v 'Roots:'` finds these walks".
   - The search does not find the walks with no roots that pass an `opts` variable: `cmd/lym/{baretemp,nocgo,llmtier,interactivespawn,tmuxisolation}_test.go` and `internal/fslink/linkcalls_enforcement_test.go` call `scankit.Walk(t, opts, …)`, and their real-tree callers pass an empty `scankit.Options{}` (seen for baretemp and fslink).
   - It also keeps multi-line literals that name `Roots:` on a later line (`internal/lymcwd/enforcement_test.go:575`, `cmd/lym/agentmessaging_test.go:169,183`, `cmd/lym/removedverbs_test.go:81`).
   - The sentence should say what the grep misses, or name the `opts` walks as well. "Every other such walk keeps its lines" depends on that set.

2. **LOW**: card 11, new text, "The new package's doc names it as lym's resolver of the state directory it hands to the packages being moved".
   - This wording goes into a committed `internal/netstate/doc.go`, and cards 13 to 15 finish the move, after which "being moved" is stale.
   - "the release and peer packages" stays true.

No other disagreement found. The constants moved to card 2 match the new `After` edges on cards 3, 21, 22 and 23 (card 24 gets it through 21). Card 6's "inside the module starts it only through `spawn.Run`" agrees with cards 9, 14 and 15 and with card 22's stated bound.

Tool calls:
- One grep of cards 13-16 and 20 for `lymnet/` and `netstate`, to look for literal allowlist keys or a twin of the `netstate` text; my context held those cards only as truncated or partial grep output.
