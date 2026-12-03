```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1, F4 and F5 change set agrees with its surroundings.

**Findings**

1. **LOW.** Changed text: `internal/hubevents/doc.go`, the F4 rewrite "so each program that records a config rewrite words it the same way."
   - Its twin in the change description still makes the claim F4 removed. `_lym/landing/summary.md:4` reads "It now also holds every config change, every call that settles a run's stop, …", and the title at line 1 says "config … record[s] hub events".
   - The F4 finding's evidence shows config writers that record nothing: `internal/hardencli/cli.go:293`, `internal/gatecli/pair.go:380`, `internal/shuttleengine/claudeengine/accountmigrate.go:77`, `internal/loomcli/pawlwiring.go:232` and `lym config reconcile --apply`. "Every config change" is therefore not what the record holds.
   - The bullets lower in the summary (lines 10 and 14) name the covered writers correctly, so only line 4's wording overclaims.

**Checked and in agreement**

- **F5:** `internal/dobbyengine/doc.go:270-271` and the `chaseStall` comment both state the exception. The `ChasedAt` field comment still holds. The hub-events bullet at `doc.go:567` ("a chase … each at the site where the act is made") and the `KindChase` comment do not contradict it. `summary.md:20` only lists the kinds.
- **F1:** `internal/creelengine/doc.go:37` (`[operator] <kind phrase> <slug>`) and `summary.md:24` still hold with the colon trimmed. The `openingSlug` comment states the trim.

**Tool calls**

- `git grep` for chase-event, `openingSlug`, kind-phrase and config-rewrite wording: twins elsewhere were not in my context.
- `grep`/`sed` over `_lym/landing/summary.md`, `dobbyengine/doc.go`, `creelengine/doc.go`, `hubevents/event.go` and `dobbyengine/severe.go`: those spans were not in my context.

I created no throwaway repositories.
