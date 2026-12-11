```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: checking that each next step, row and test the fix introduced can be reached from the state it names and makes progress.

**Throwaway repositories:** none created.

**Findings:**

1. **MEDIUM.** Changed text: D6's first bullet, "The verdict reads every value of that reflog through `gitrepo.Repo.Reflog`", together with the new tier0 verdict row "the squashing machine's own realign after its push entry".
   - Summary: the bullet has a `fabriccore` verdict calling `gitrepo`. The Constraint says the verdict sits in `fabriccore` with no git or I/O (PATTERN-fabric-core). So the reflog read has to be the engine's, and the new tier0 row cannot reach the push-entry case.
   - Evidence: D6 opens "One `fabriccore` verdict judges…". The Constraint reads "Its rule and D6's verdict sit in `fabriccore` with no git or I/O (PATTERN-fabric-core)".
   - Why the row is inert: if the engine reads the reflog and hands the verdict a last-held tip, the row "its own realign after its push entry" gets the same inputs as the twin rows (last-held T, origin S holding T's twin). If the read kept the `fabriccore.TrackingValues` truncation, the row would still pass. Only the tier1 outcome "The first clone ends level with origin's new tip" catches that.
   - Way forward: either have the engine read every value through `gitrepo.Repo.Reflog` and pass them to the verdict, so the row feeds it a reflog whose newest entry is `update by push`, or drop the tier0 row and rely on the tier1 outcome.

2. **LOW.** Changed text: D8's "only when its outcome differs from the previous attempt's outcome on the same day", and the matching dobby criterion.
   - Summary: D8 names no place where the previous attempt's outcome is kept, and does not say whether the day's first attempt writes a line.
   - Evidence: D4 keeps only "its own stamp per hub". With no prime owner recorded, every machine's dobby tries (D4's bound), so it is unclear whether "previous attempt" means this machine's or the hub's. The tier0 criterion cannot pin the "repeat leaves none" row until that state is named.

3. **LOW.** Changed text: the dobby criterion's "driving the job through the dobby's `Deps` seams with the fabric verb and the event write stood in, as the existing cache-trim tests there do".
   - Summary: `Deps` has no seam for the fabric verb or for an event write, and nothing in the record says to add them. The cache-trim test stands in only `Deps.TrimBuildCache`.
   - Evidence: the `Deps` fields in `internal/dobbyengine/loop.go:59-117` include no event writer and no squash verb. The event write goes through `hubevents` directly, in `events.go` and several other files.
   - Way forward: name the new `Deps` fields the job adds, the squash verb and the event write, so the criterion can be carried out as written.

**Tool calls:**
- One `grep` of the `Deps` struct in `internal/dobbyengine/loop.go` and of the files that import `hubevents`. My context had no view of `Deps` or of how the dobby writes events.
