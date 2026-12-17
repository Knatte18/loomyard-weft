```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the proposals carried out as given, F16, F17 and F18 (F15 was fixed differently).

**MEDIUM — D6's keyless knock-off for a board item, and D11's new role-file rule.**
A knock-off about a note, a draft or a tidy removal never gets the reminder or the end event the orch role promises.
- The orch role says of every knock-off: lym reminds the operator of it on Slack until the event that settles it (`contracts/orchrole/orch-role.md:213-214`).
- `trackOperatorPosts` records only a knock-off "about a listed run", and a run no longer listed ends its posts (`internal/dobbyengine/operatorposts.go:47-53`).
- `operatorPostEnded` settles a post only by where its run stands (`operatorposts.go:142-163`).
- So a keyless knock-off whose slug is a note or a draft is never tracked. It gets one mention and no reminders. When the slug matches no listed run, no end event exists.
- D11 now adds such items to the `Knock-offs` section without saying this, so the section's reminder sentence becomes false for them. Neither D6 nor D11 records that the user note is the only lasting channel for these items.
- Concrete case: at `full` the operator misses the single mention, and nothing reminds them again. The added entry's "reaches the operator at once" still holds; a "reminded until settled" reading does not.

**LOW — D6's "one per entry, its slug the entry's".**
A triage line of N notes whose `note-to-task@full` reads `operator` sends N knock-offs, and each one mentions the operator.
- Mentions are deduplicated per slug and key (`internal/slackengine/knockoffmention.go:53-55`), so different note slugs each ping the operator's phone.
- D6 states no cap and no single post naming the line. A large sweep line turns into a burst of N phone notifications.

**No findings for F16 or F18:**
- F16: the "last `way forward:`" rule fits `refusedStart`'s text, since outer wrappers only add prefixes.
- F18: the `RuleBudget` rows and the arbiter prompt order the criterion names exist as stated.

Throwaway repositories created: none.

Tool calls:
- grep for `keyless` across internal: to find what consumes a keyless knock-off, which my context did not show.
- grep in `internal/slackengine/knockoffthread.go`: for the open knock-off and reminder model.
- grep for `end event` / `OpenKnockOff` in `internal/dobbyengine`: to find where knock-offs end.
- read `internal/dobbyengine/operatorposts.go:45-200`: for the tracking and end-event rules of operator posts.
