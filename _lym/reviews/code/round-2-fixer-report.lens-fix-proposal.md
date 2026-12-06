```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's F2 proposals as the fixer carried them out (commit 2e93675d7 and the `_lym/landing/summary.md` edits).

1. **LOW — stale Times notes in `_lym/landing/summary.md` (lines 64–69, "Times" section).**
   - The note "measured before the leave-out batch, the fixer-change leader, the memory-pressure stop mid-bisection and the removed landing commit came back as phases" does not list the two phases this fix adds to `TestFinalizeQueue_BisectsAFailedBatch`: the budget-only bisection prefix and the first-gate memory-pressure stop.
   - It also does not say that the 21–37 s finalize-queue flow figure predates them.
   - Evidence: the new phases at `finalize_queue_bisect_test.go` run sequentially on the same hub, and the earlier bullet that mentioned them was removed.
   - The change description now understates what the unmeasured figures leave out.

2. **LOW — the moved `PushNow` assertion carries no `Loosened-Check` trailer.**
   - The proposal moved the assertion from `AChainOfOwnTipsReadsAsOwedUntilTheParentPushes` to the first landing step (`landlocally_integration_test.go:234`), as the review proposed.
   - The old assertion also covered the landing recorded after the push-lock wait, which re-runs the recording that sets the flag.
   - The new assertion pins only the first landing's recording.
   - If the recording of a later or held landing stopped setting `PushNow`, nothing now fails.
   - So the check is looser in one respect. Commit 2e93675d7's message has no trailer for it, and the earlier trailer (682296043) still gives a structural reason rather than a measurement.
   - The red-check broke `parent.go:805`, which the first step catches. That shows the first landing is pinned. It does not show that the later landing is.

3. **LOW — the reed-session loosening still has no measured cause, so F8's premise is only partly resolved.**
   - The review's own proposal leaves the resume check (e004b2495) loosened.
   - The summary's bullet "The resume refusal at tier1 reads reed's state file absent…" stays as a structural reason.
   - This is a leftover of the proposal, not a defect the fix introduced.
   - The fixer-report should list it as deferred to the parent, since no measurement is possible from here.

I looked for a flake or ordering break in the two new phases and found none.
- Both use fresh slugs after `clearQueue()`.
- The gates key on `budgettwo.txt` and on the detached `HEAD`, so shared-hub state does not leak in.
- The red-checks show both phases fail with their branches broken.

Throwaway repositories created: none.

Tool calls made: none. My context already held every file and diff the lens needed.
