```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix change set for sibling or twin text left stale.

**Findings**

1. LOW — `internal/loomcli/parentpush_integration_test.go`, doc comment of `TestParentPush_PlainRunsOnThePrime` ("Each scenario takes the next unused run…").
   - The new step `ALandingCommitRemovedFromTheParentIsNotPushedUntilItIsMergedAgain` adds its own run with `f.addRun("removed", ...)` and never calls `nextRun()`, so the sentence is no longer true.
   - The comment's list of scenarios also omits the removed-landing case.
   - It is a stale sibling a reader would notice.

2. LOW — `_lym/landing/summary.md`, line 24 and the "Times" section.
   - Line 24 still says "The 16-pair leave-out hub is gone". F2 now adds a leave-out phase that builds about 14 pairs on the shared hub, so the claim is misleading.
   - The Times table and the "longest tests" bullets were measured before the added phases (the leave-out batch, the fixer-change leader, the mid-bisection phase and the removed-landing step). I did not check whether they are stale.
   - The summary's design-decisions list also does not mention the restored phases.
   - This is part of the summary the reviewer judged against, so it matters.

3. LOW — `internal/loomcli/finalize_queue_bisect_test.go`, file header.
   - It says the phases "cover which run the bisection blames and what lands then".
   - The new last phase covers a halt with nothing landed. The header sentence is slightly narrower than the file now.

**Checked, consistent**
- The `leftOutMemberSlugs` → `plainPushRunSlugs` rename left no stray references (grep over `.go` and `.md`).
- No code or doc names the deleted tests (`TestDisagreeingSeedRefusal`, the two `runpusher` tests) or `TestLoomPreBootstrapPair`.
- The F12 comment fixes match the live test name `TestLoomVerbsOverABadReedPair`.

**Out of scope**
- Docs outside the change set still name the old test names (`TestLoomFailedReedUpRefuses`, `TestLoomPreBootstrapPair`, `TestRecordSeedStuck_ResumeRunsDiscussion`).
- They are historical benchmark and research reports, where stale names are expected.

**Tool calls**
- 1: a grep over the repo for deleted or renamed test names and helpers. My context did not show whether any doc or comment outside the edited files still names them.

No throwaway repositories created.
