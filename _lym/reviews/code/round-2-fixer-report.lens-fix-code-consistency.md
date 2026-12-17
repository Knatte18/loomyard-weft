```yaml
lens: fix-code-consistency
outcome: reported
```

Task: I checked whether the fix's change set agrees with its surroundings (fix-code-consistency lens).

Findings with an unchecked set: none.

**MEDIUM: `_lym/landing/summary.md:14`, "held each hub for under two hours"**
- The fix removed this claim from the report's first decision finding. It now says `cs` was held until the approval and hold lift at 20:18, and that `sbone`'s commit "was still refused after the approval".
- The change description still says the missing policy "held each hub for under two hours".
- It also contradicts the sentence the fix added a few lines below, that `sbone`'s commit "was refused after the approval too".

**LOW: board note `tenting-git-policy-missing`, last line of "Seen", "It held each hub for under two hours."**
- This is the same stale claim in the note the report's finding names with "Filed as". The fix did not update it.
- I read it with `lym board get tenting-git-policy-missing --body`. A search for "under two hours" returns no other board entry.

I created no throwaway repository.

Tool calls:
- `lym board find` over the stale phrases, because my context held only a few of the board entries.
- `lym board get tenting-git-policy-missing --body` plus a grep over the report, index, summary and discussion files, because my context lacked the note body and needed a fresh sweep for twins of the removed claims.
