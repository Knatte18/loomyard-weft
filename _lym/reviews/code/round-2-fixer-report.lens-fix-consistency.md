```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's change set for places where a sibling or twin text still disagrees with it (lens fix-consistency).

**Findings**

1. **LOW** — `_lym/landing/summary.md:13-14`, the `NarrowsToPair` bullet.
   - It says "Sessions of the prime keep the area's whole domain. So do the orch, a run's driver, tackler and piecer, and their numbered forms."
   - The fixer added a rule to the same file's Design decisions, so the file now disagrees with itself. The code's `hubWideRoles` also holds webster's Merriam and recovery roles, the weaver's batch role and the two gate fixers.
   - The overview paragraph and the `hubWideRoles` doc comment (`internal/areacli/session.go:94-102`) list them. The summary bullet does not.
   - The review's Rejected list already noted this staleness as the fixer's to fix. The fixer edited the summary and left the bullet as it was.

2. **LOW** — `_lym/landing/summary.md:17-18`, the `SessionRuleset` bullet.
   - It says the ruleset "keeps every rule but the hub-wide write grant on the hub root".
   - The code now also drops the area-root rule (`internal/areaengine/session.go:96-99`) and grants `places.TempDir` in its place. The new Design bullet on the shared temp directory sits beside text that still describes the old rule set.
   - The same section's creel-daemon claim (`summary.md:66`) is stale in the same way: `RefuseSpawnOutsideArea` now refuses it. The Tests list (`summary.md:70-72`) still names tests that are now subtests. The fixer did not touch these lines.

3. **LOW** — `internal/areacli/session.go:94-102`, the `hubWideRoles` doc comment, against the new wording in `docs/overview.md:1103` and `internal/areaengine/session.go` (`NarrowsToPair`).
   - The overview now gives two reasons: the prime "has no task pair to narrow to", and the listed roles each start strands through the tmux server.
   - The `hubWideRoles` comment still gives only the strand-starting reason. It also says "The orchestrator acts across the hub's worktrees", which is a third reason.
   - This is not a contradiction. It is a small mismatch between the overview and the comment that shares the same list.

**No findings** on the other twins I checked. A repo-wide grep found no remaining "own temp directory" claim for the session's temp directory outside the files the fixer edited.
- `session.go:43` and `:65` say "own domain", which is correct.
- The areacli `doc.go`, areaengine `doc.go`, `SessionPlaces.TempDir` and the verb's Long text all now say the area's temp directory is shared.

**Tool calls (1 of 6)**
1. `grep -rn -i "own temp|session's own|every session of the prime|whole domain"` over `internal`, `docs` and `_lym/landing`. My context did not show whether any other file still called the temp directory the session's own, or repeated the prime-session claim.

No throwaway repositories created.
