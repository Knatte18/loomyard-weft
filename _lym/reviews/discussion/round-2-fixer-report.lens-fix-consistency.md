```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: I checked whether the changed D3, D6, Scope In and acceptance text still agrees with the sibling decisions, rows and cross-references it touches or depends on.

**LOW.** The changed D6 text says: "Each landing the dobby counts is also listed in its state record as one to prune (new), as `LandedSinceDescribe` lists one to describe."
- **Summary:** D6 now adds a new list to `internal/dobbyengine`'s state record and to its landing count. The fix's twin edit to Scope In covered only the creel verb, so Scope In does not list this change.
- **Evidence:** Scope In names `internal/autonomyengine`, `internal/creelengine`/`internal/creelcli`, `internal/orchcli`, `internal/shuttleengine` and `internal/stopclass`. The new prune list lives in `dobbyengine`'s `State` and in `countLandings` (`internal/dobbyengine/tidy.go:164`). Scope In's only `dobbyengine` touch is the routing of "the dobby's own lines", and a reader checking Scope against D6 would notice the gap.

The rest of the change set agrees with its surroundings:
- **D3 against D4:** D4's "settles the original unanswered if it is still open" (line 185) now has the new settle verb to use.
- **D3 against D1:** D1's chase lines handed to the module in process match D3's new rule that a chase line for a forwarded question is no new item.
- **D3's sweep paragraph:** "neither relayed a reply to nor settled" still holds now that the module settles the original.
- **D6's Bound and acceptance:** "A note whose task has not landed stays" and "At `halts`, nothing is removed" agree with the new list rule.
- **Acceptance bullets:** the D3/D4 and D6 bullets match the rewritten decisions.

Further tool calls: none.
