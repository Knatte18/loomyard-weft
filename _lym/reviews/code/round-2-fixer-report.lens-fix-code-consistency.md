```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the fix-code-consistency check of the F12 and F5 change set.

Sets left unchecked: none. I searched the F12 sites (pre-verify and no-failed-run descriptions) and the F5 sites (solo-landing paths).

1. **MEDIUM: `pattern/PATTERN-landing.md` was not updated with the F12 exception.**
   - Changed behaviour: a lock-free pre-verify whose gate fails with no failed run halts nothing and runs no fixer. `doc.go`, `finalize.go`, `finalize_preverify.go` and `summary.md` say so.
   - Stale lines:
     - Line 18 says the pre-verifying run "runs its own fixer on a failure then".
     - Line 55 says "A bisection prefix, and the gate of a run gating alone, halt so at once, with no fixer." A pre-verify is a run gating alone, and it no longer halts.

2. **MEDIUM: the "Remaining solo landings" bullet in `_lym/landing/summary.md` claims a closed set the code does not hold.**
   - The bullet says "Three paths still land one run alone while others may wait".
   - Other paths also land a run alone while others wait:
     - a budget-only batch give-up (`finalize_batch.go:569`, "each run lands alone");
     - `batchStepGiveUp` after the parent keeps moving (`finalize_batch.go:339-361`);
     - the rebuild cap (`finalize_batch.go:497`);
     - a run with outcome `failed` or `conflict` (`doc.go:133-134`, and `PATTERN-landing.md:62-63`).
   - The three named paths are the ones the F5 ruling accepted. The bullet should not present them as the only ones: drop the count, or scope the sentence to those accepted exceptions.

Tool calls:
- grep for pre-verify and no-failed-run descriptions across the repo: my context held only `landingshed` excerpts.
- grep for solo-landing sites in `finalize_batch.go`, `finalize.go` and `doc.go`: my context held only parts of those files.
- read `pattern/PATTERN-landing.md`: my context had never shown it.
