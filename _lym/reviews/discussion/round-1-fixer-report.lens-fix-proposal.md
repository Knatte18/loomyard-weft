```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the proposals the fixer carried out as proposed. I built a concrete failing case against F1 and F4. F2, F3, F6, F7, F8, F9 and F10 held: the count rule in F3 misses no other copy wrapper, since `flowrig_integration_test.go` has only `copyHub`, `copyRegistered` and `beamHub` (line 83).

Findings:

1. MEDIUM. Concerns D9's new kept step "a re-exec whose record another dobby rewrites during the wait posts no notice" and the hold "of tens of milliseconds" before the rewrite (the F1 proposal).
   Summary: with a rewrite after only tens of milliseconds, the step can pass without reaching the suppress branch it is kept to test.
   Evidence: `Run` reads the record to choose re-exec or fresh before it takes the lock (`internal/dobbyengine/loop.go:364`, `ReadsAsReexec(geom.StatePath, os.Getpid(), d.startTicks)`). Only a re-exec calls `postRefusedReexec` (`loop.go:408-410`). The suppress branch is `record.PID == os.Getpid()` at `loop.go:735`.
   If the rewrite to pid+1 lands before `ReadsAsReexec`, the start reads as fresh and is refused with no notice. That gives `ErrDobbyRunning` and no notices, the same two things today's test asserts (`loop_test.go:451-459`), so the step passes for the wrong reason.
   Today's 500 ms sleep made that race negligible; tens of milliseconds make it plausible on a loaded machine. The lock stays held throughout this step, so D9's guard "sets the fresh-start wait below its hold" does not apply to it.
   The same short hold also lets the release step's lock come free before `Run` reaches `AcquireWriteLockWithin`. That step's rule, "a lock released during its wait", then goes unexercised. Its "start re-exec" log assertion still catches a misread start, but not the wait.

2. MEDIUM. Concerns D1's added battencli candidates: the pause-cover refusal, `TestPreDriveCheck`, continue-pass and resume-parked, the pre-step refusal kinds and the window reopen (the F4 proposal, its first option only).
   Summary: once these rules become pure rows, D6 lets the wired `tier0` tests go. No kept flow then shows that `battenCLI` calls each function and acts on its answer, which D1 ("the mapping itself is proven by a kept flow") and D3 ("a kept flow asserts the wiring") rely on.
   Evidence: no `tier1` flow file reaches `preDriveCheck` (`internal/battencli/arm.go:860`) or `reopenWindow` (`window.go:66`). A grep of `*_integration_test.go` matched neither, nor any pause-cover refusal of `batten run`; the only pause hit is a dobbyflow classification row (`dobbyflow_integration_test.go:206`). The resume-parked hits in `pairflow_integration_test.go:89` and `:901` cover the act rule and the run verdict, not the pre-run resume-parked path.
   The review's second option was left undone: naming in D3 the `tier1` flow that takes each. That option is the only one that keeps the wiring tested.

3. MEDIUM. Concerns the D9 acceptance criterion "a lock test sleeps only for such a hold", read against D9's step "rewrites the record ... after a hold of tens of milliseconds" (the F1 proposal against F5's rewrite).
   Summary: the rewrite step's sleep comes before an `UpdateState`, not before a lock release, so it is no hold. The criterion as written fails on the tree D9 describes.
   Evidence: today the rewrite test holds the lock with `holdLoopLock`, then a goroutine sleeps and calls `UpdateState` (`loop_test.go:444-448`). The criterion names only "such a hold", meaning a lock wait or lock hold of at most 500 ms.

I created no throwaway repository.

Tool calls:
- Read `loop.go:340-369` and `postRefusedReexec`: my context lacked where `Run` classifies the start relative to taking the lock.
- Grepped battencli's copy-helper call sites and hub-returning helpers: my context lacked whether other wrappers escape the F3 count.
- Grepped battencli's production and tier1 files for preDrive, reopen, pause-cover and resume-parked: my context lacked whether any `tier1` flow reaches the F4 rules.
