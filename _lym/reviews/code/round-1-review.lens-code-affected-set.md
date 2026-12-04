```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads or describes it, and flag whatever the diff leaves wrong.

**Per change, the set found:**

- **`newChainBisection` gains a `leaderFirst` parameter.** Callers are `bisectBatch` (finalize_batch.go:368) and `TestChainBisection_FindsFirstFailingCommit` (finalize_batch_test.go:333). Both are updated. Covered.
- **New `leadsBatch` and `preVerifiedAtTaskHead`.** The only caller is `landUnderLock` (finalize.go:650). Covered.
- **Behaviour change: a fixer-change run that its pre-verify judged at the task head may now lead a batch.** What reads or describes this rule:
  - The `landingshed` package doc, doc.go:93-98. Updated. Covered.
  - The `landUnderLock` doc, finalize.go:527-528. Updated. Covered.
  - The Finalize doc block at finalize.go:225-243. Line 241 still reads "A run whose attempt record holds a fixer change leads no batch and joins none." **Not covered.** This is finding 1.
  - `pattern/PATTERN-landing.md`: the Leader, Batch, Bisection and Alone bullets are updated. The Leader bullet's wording is off. This is finding 2.
  - The `PATTERN.md` overview line for `PATTERN-landing` does not mention fixer changes, so it needs no change. Covered.
  - `docs/overview.md:1555-1575` describes Finalize without the fixer-change batch rule, so nothing there is stale. Covered.
  - Existing test `ARunWithAFixerChangeLeadsNoBatch` (finalize_queue_integration_test.go:509) has no pre-verify, so the change is unjudged and the run still leads no batch. It stays valid. Covered.
  - `memberMayLand` / `judgeMember` (finalize_batch.go:574-577, 607) still refuse a member holding a fixer change. That matches the declared text ("lands in none" until judged; only leading is allowed). Covered.
  - The `memberFacts` `FixerChange` row (finalize_batch_test.go:33) is unchanged and still correct. Covered.
- **File-length ratchet.** `finalize.go` is 1717 lines and the ratchet entry is 1717. `finalize_batch.go` is 809 lines, under 1000. Covered.
- **Declared PATTERN change (`PATTERN-landing`).** The Batch bullet, PATTERN-landing.md:33-34, carries the declared text, with "current" added before "Finalize entry". It landed. Covered.
- **Commit messages.** b445411 carries a `Root-Cause:` trailer naming `landUnderLock`'s refusal, and the diff removes that refusal. No `Pattern-Departure:` or `Loosened-Check:` trailers are present or needed. Covered.

**Findings:**

1. **LOW, consistency.** Location: `internal/landingshed/finalize.go:241`. The Finalize doc comment still says a run whose attempt record holds a fixer change "leads no batch and joins none". Under the diff, such a run leads a batch once this pass's pre-verify passed at its task head. Evidence: finalize.go:241 against `leadsBatch` at finalize_batch.go:247-262. Fix: reword the line to match doc.go:95-98. For example: "A run whose attempt record holds a fixer change joins no batch, and leads one only once this pass's pre-verify passed at its task head."

2. **LOW, consistency.** Location: `pattern/PATTERN-landing.md:30`. The added Leader line reads "So does such a run whose fixer change its pre-verify passed…". Here "such a run" refers back to "the run that takes the lock with no outcome". But a run holding a let-through fixer change takes the lock with outcome `failed`: `keepOutOfBatches` sets it at finalize_queue.go:233, and `actOnOutcome` returns `queueAlone` at finalize_queue.go:112-113. The two halves of the bullet contradict each other. Evidence: PATTERN-landing.md:29-30. Fix: name the run directly, for example: "So does a run, whose work the parent does not hold, whose fixer change its pre-verify passed at its task head; its outcome is cleared."

I created no throwaway repository.

Tool calls:
1. A grep for `newChainBisection` callers and for docs stating the batch-lead rule. The context had no repo-wide search.
2. A read of the relevant part of `docs/overview.md`, the `PATTERN.md` line and a stencils grep. The context lacked the overview and the rule index.
3. A grep of tests for fixer-change batch assertions, plus PATTERN-landing.md:14-30. The context lacked the existing tests that assert the old rule.
4. A read of `ARunWithAFixerChangeLeadsNoBatch` (finalize_queue_integration_test.go:500-540), to confirm it still holds under the new rule.
