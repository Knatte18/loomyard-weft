```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (F2, F3, F5, F7, F8).

1. **LOW: `docs/overview.md`, the added sentence "`start` and `resume` refuse a run parked at a dependency wait row with the retryable kind `parked`" (F7).**
   - The claim is unqualified, but the dobby's `start --resume-parked` is a `start` over a parked run and is not refused.
   - The summary says the refusal covers `lym loom start` and `lym loom resume` "unless the dobby's `--resume-parked` pass starts the run". `internal/loomcli/doc.go:107` states the same exception.
   - The proposed wording dropped it. "the dobby resumes the run" does not say that it does so through `start`.
   - Fix: add "unless the dobby's `--resume-parked` pass starts it".

2. **LOW (weak): the same insertion's placement (F7).**
   - The next sentence is "`lym loom resume` wakes a halted run's live, parked driver through the same branch."
   - "the same branch" points back to the driver-resume text earlier in the paragraph. It now follows two sentences about refusing a "parked" run, so it reads as if resume wakes the driver through the parked refusal.
   - The paused sentence already sat in between, and the insertion pushes the referent further away.
   - Fix: put the two new sentences after the "`lym loom resume` wakes …" sentence.

No findings for F2, F3, F5 or F8.

Tool calls:
- Grepped `refuseByAct` and `StartParkedKind` to check the refusal's envelope and exceptions; my context did not hold `ownercheck.go` or `shedrun/paths.go`.
- Grepped `runningStep` and the respawn-cap branch in `innerrun.go` to check F3's "generic running wait" claim; my context held only the file's doc comment.

No throwaway repositories created.
