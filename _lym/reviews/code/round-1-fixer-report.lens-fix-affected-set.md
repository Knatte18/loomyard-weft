```yaml
lens: fix-affected-set
outcome: reported
```

fix-affected-set: checking that the fix for F1 covers every member of any set its premise rests on.

Findings left unchecked: none.

no findings

F1 names one missing case: `HomeGone` with `Landed` empty, which the review says no row pins. `places.go:230` is the only site in `internal/kwinplace` that clears a home on `HomeGone`. The rows in `places_test.go` that set `homeGone` cover a landed desktop, a landed desktop under a fallback anchor, and now no landed desktop (line 210). The new row covers the missing member.

Tool calls:
- `grep -rniE 'homeGone'` over `internal/kwinplace`: my context lacked the occurrences in `flow.go` and `flow_test.go`.
