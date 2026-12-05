```yaml
lens: fix-consistency
outcome: reported
```

I checked whether the fix's changed text agrees with the sibling decisions, criteria and cross-references around it.

1. **MEDIUM**, D5 create-write bullet ("The changes a merge and a kind change make by themselves pass too: …", plus "The guard's field diff does not compare `created` … since `replayFields` holds no such field"). The fix now lists the field changes a merge and a kind change make by themselves, and it uses `replayFields` to say which fields the diff compares. That list misses the `released` stamp, which `replayFields` does compare (the field named "released"). On the one-write release, `stampReleases` sets `Released = now` for a task that leaves a note queued (`internal/boardengine/queue.go:81-99`), and it runs in the same write path before the guard. The bullet allows "status" but not the stamp that follows it. Read against "Every other change is refused", the stamp change gets the create-and-release write refused, which is exactly the write F1's fix was meant to make work. The twin of the `created` sentence is missing: the release stamp a null status brings should be allowed too.

2. **MEDIUM**, D1 Bound, the added "D5 refuses the later one, since its note no longer loads as a note". This only holds when the orch writes first. D5 guards only the triage strand. When the agent writes first, the orch's later sweep write isn't refused at all: it finds a task, and the sweep takes draft tasks by design. D5's own Bound states only the orch-first case ("A note the orch took first is gone or a task when the agent's write lands, so that write is refused"). D1 should give the agent-first order its own outcome: the orch's sweep sees the agent's task. A draft task in a live project is the orch's to release, and the orch skips a released one.

3. **LOW**, D7, the role-autonomy.md bullet "The Releasing notes sweep leaves a note whose `triage_skip` holds a reason, until the reason is cleared." Scope's Out list still says "The orch's own Releasing notes sweep of uncovered notes and draft tasks." D7 now changes that sweep's rule, so the Out line reads stale. It should be narrowed so it no longer excludes the skip rule D7 adds.

4. **LOW**, D5 create-write bullet allowing "the `order` of a project that named a removed listed slug, rewritten". That project is an entry outside the listing. The refused list still leads with "an entry outside the listing" without excepting the merge's order rewrite, and the reader has to reconcile it with the later "an `order` change beyond the merge's own rewrite". The first item should name the exception.

Created no throwaway repository.
- Tool call: grepped `stampReleases` in `internal/boardengine/queue.go`, to confirm which field a release stamps. My context had `replayFields` but not the stamping code.
