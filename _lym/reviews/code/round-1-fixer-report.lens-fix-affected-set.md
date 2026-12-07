```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the set searches for F1 and for the program-only wording findings (F3, F9, F10, F11).

Unchecked findings: none.

**LOW** — `internal/gatecli/farmroute_test.go:223`, a twin that F10/F11 left stale.
- **Summary:** the field comment still says `toolSkipsStand` keeps a pass "whose tests skipped for a missing program".
- **Evidence:** `farmRerunCause`'s doc (`internal/gatecli/farmroute.go:521`) says it keeps a passing result whose tests skipped "for a program or host capability the farm lacks". F10 and F11 corrected this same wording in `green.go`, `run.go` and `counters_test.go`.

I found no other stale site for F1, F3 or F9: no remaining text in the searched files says a moved test that cannot run leaves the tier green.

Tool calls:
1. grep for program-only skip wording across `internal`, `contracts`, `docs` and `cmd`: my context held only a narrower search from before the edits.
2. grep for statements about moved tests, carrying and reruns: needed to find any F1 twin outside the edited sentences.
