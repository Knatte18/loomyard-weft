```yaml
lens: fix-consistency
outcome: reported
```

I checked how well the fixer's change set agrees with the rest of the decision record (fix-consistency lens).

1. LOW. `## Acceptance criteria`, the D4 review criterion, line 173: its wording disagrees with D4 at line 95.
   D4 line 95 says a `not started` field means `lym peer start` here, "run by the operator from a shell outside any tent", with no condition.
   Line 96 then has a tented orch ask the operator.
   The criterion says both verbs are "run by the operator outside a tent when the orch is tented".
   So D4 makes `lym peer start` the operator's step in every case, while the criterion makes the operator run it only when the orch is tented.
   D4 and its criterion should use the same condition.

2. LOW. D2's no-meeting and not-linked bullets, lines 66 and 71: they send the sender to `lym peer join <machine>` and `lym peer start` with no tent caveat.
   D4 now says both verbs refuse inside a tent (`internal/peercli/join.go:30-33`, `internal/peercli/start.go:95-97`), so a tented orch asks the operator.
   Line 71 carries "(D4)", which points there, but line 66 has no such pointer.
   The same verbs are therefore offered as the orch's own step in D2 and as possibly the operator's in D4.

3. LOW. D2 criterion, line 171: its list no longer reads as one sentence.
   The fix ends the not-taking-mail item with ";" and leaves "and the read error for a record that does not read;" after it.
   That gives "...predates peer mail; and the read error ...", a stray "and" after a semicolon.

4. LOW. `_lym/discussion/support-log.md:64` records the reason the fix dropped from D1's Bound.
   That line reads "D1's Bound accepts it, since a lock probe would disturb a starting peer service".
   The Bound now gives a different reason: each post is already bounded at its hour, so no liveness check is added.
   It also now accepts the revoke case.
   The support log still states the old reason with no note that a later round replaced it.

Tool calls:
- One grep of `support-log.md` for the old wording ("probe", "lock", "first check", "whichever", "revoke"), because my context held only its first 30 lines.
- In the same call, a grep of the edited `decision-record.md` lines, because I needed their line numbers after the edits.

I created no throwaway repository.
