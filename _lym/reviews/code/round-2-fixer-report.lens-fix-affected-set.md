```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

F6 is the only finding, and its premise is one line, `_lym/landing/summary.md:3`. I searched `_lym/landing` and `internal/heddleengine/placement-rules.md` for "stands once", "every rule" and "rule once". The overclaim appears in no other place. The title at line 1 and the board-policy bullet at line 16 ("cut to each rule once") are scoped to the shipped text. The fixed line 3 doesn't contradict them. Line 3 now matches Design decisions at lines 31-37, which lists the post-landing writes.

Unchecked: nothing.

Throwaway repositories created: none.

Tool calls:
1. `grep` over `_lym/landing` and `placement-rules.md` for the overclaim phrasing. My context held only `summary.md` and not the rest of that directory or `placement-rules.md`.
