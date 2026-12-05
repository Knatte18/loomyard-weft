```yaml
lens: fix-proposal
outcome: reported
```

The fix-proposal lens challenged F15's proposal. That was the only finding, and it was fixed as proposed.

I tried to build a case where leaving every triage-agent task draft for the orch strands it. I found none. The proposal holds against the code:
- **Releasing the drafts at `full`:** the orch takes the `release-draft` row at `full` (`internal/stopclass/actions.go:205-208`, `full: VerdictOrch`). `role-autonomy.md:188-190` has the orch release every draft task where that row names it. So the drafts the agent leaves always have a releaser.
- **The draft status after the write:** `applyDraftRule` drafts any task made from a note whose status the write leaves empty. That covers no status, null and `""`, since the triage write passes no released slug (`board.go:161-177`). `stampReleases` stamps no draft, because `releases` needs `Queued`. The guard runs after both, so "the created task's status after the write must be `draft`" holds for every write the stencil allows.

- **LOW**, Acceptance boardengine bullet, refused list:
  - **Summary:** the fix added "a release of a task the write made (a status other than `draft`)" but kept "a release of a task the write did not create". D5's refused list now says "a release of any task", so the criterion splits into two rows a rule that D5 states once.
  - **Evidence:** decision-record.md:139 reads "a release of any task". decision-record.md:260 still lists both release items.

No throwaway repositories created.

Tool calls:
1. Grepped `internal/stopclass` and `role-autonomy.md` for `release-draft` and `darn-from-note`, to find who takes draft release at `full`. My context had not seen the stopclass rows.
2. Grepped `internal/stopclass` for the `ActionReleaseDraft` and `ActionDarnFromNote` row sites, to locate the row definitions.
3. Read `internal/stopclass/actions.go:195-210`, to read the row levels.
