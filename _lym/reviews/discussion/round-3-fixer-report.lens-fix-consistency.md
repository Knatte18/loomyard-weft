```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-3 change set agrees with its surrounding decisions, criteria and cross-references (fix-consistency lens).

- MEDIUM — support-log Turn 4, the new bullet on git spawned through `gitexec` outside `gitrepo`. It ends "both are reached only from the `lym fabric` verbs D10 already decides". That contradicts the record. D10 and the plan note say `lym webster reset` reaches `fabricengine`'s `ResetPairCode`, and that function sits in `internal/fabricengine/destroy.go:2852`. The same Turn 4 list also names `lym webster reset` as a writer reaching it. So destroy.go is reached from a webster verb as well, not only from `lym fabric` verbs. The bullet should name webster's reset, or drop the "only" claim.
- LOW — D6's new refusal "a `--soft` reset while a merge is in progress or the index holds an unmerged entry" has no matching row in the tier-0 `Decide` table criterion. That criterion lists every other D6 refusal row by row, and this change added the rule without a row.
- LOW — D9's new probe of the host-git policy's config directory refuses with the way forward of D9's text: copy the shipped policy into `_tenter/` and approve it. The new criterion row also expects a message naming `_tenter/`. A writable host-git config directory comes from the agent policy's grants, so the way forward is consistent. But D7's own refusal for a missing or unapproved host-git policy names a different directory. D9 should say which policy the probe's refusal means, so a reader does not mix the two up.

Throwaway repositories created: none.

Tool calls:
- grep for `ResetPairCode`'s file and for callers of housekeeping: my context did not show where `ResetPairCode` lives, which I needed to judge the support-log claim.
