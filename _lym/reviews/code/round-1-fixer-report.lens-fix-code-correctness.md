```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fixer changed for F1–F6.

**MEDIUM: `judgeRunLockHolder`, `stopped := paused || (!parentLocked && t.atQuestion(slug))` (`internal/pairteardown/skip.go`)**
- The lock-holder pass ignores `Request.QuietAtQuestion`, so a run waiting at a question is ended by removals that never set the flag.
- Example: `originseams.go:171` (`Local: true, RefuseWhenBusy: true, Verdict: EntryEnded`) skips the quiet wait on its verdict. It reaches `awaitOrPass` with the run lock held by a step whose agent is asking.
- Before the fix this waited `runLockWait` and refused with `ErrDriverBusy`. Now it passes at once, then `endOwned` ends the processes.
- The fabric-remove ended and owned-elsewhere branch behaves the same way.
- The new field doc says "Set it only for a removal the operator asks for, since it ends a run that waits for an answer", which the code does not enforce.
- No test catches this: the fake replaces `awaitOrPass`, and `TestAwaitRunLockOrPass` has no request flag.

**MEDIUM: `agentsAtQuestion` / `allAtQuestion` (`internal/pairteardown/atquestion.go`) and the F1 bullet in `_lym/landing/summary.md`**
- On an LLM-driven run the idle writer is very likely never read as quiet, so F1's symptom remains there.
- The driver is itself a shuttle run with `OutputFiles: []string{reportPath}` (`driverspec.go:58`).
- While it drives, it ends its turn with the loop as a background job (`shed-template-driver.md:26,32`). That reads `busy`/`background`, so `allAtQuestion` returns false.
- Once parked, its report exists, so it reads `idle-done`, which also returns false.
- The LLM driver is opt-in (`loomengine/template.yaml:35`); the default Go driver has no such session.
- I inferred that the driver's run record sits under the task anchor with outcome running; I did not read `StartDriver`.

**LOW: the F1 tests**
- Nothing tests `agentsAtQuestion` or `sessionReadings`, or the `t.atQuestion = t.agentsAtQuestion` wiring in `New`.
- If `sessionReadings` read the wrong anchor, or `agentsAtQuestion` returned false always, every added test would still pass. All of them fake `atQuestion` or call `allAtQuestion` directly.

I found nothing wrong in the `driverChecksSkipped` restructure, the F2 tests or the F5 and F6 comments. I created no throwaway repositories.

Tool calls (all read-only):
- grep for the driver strand symbols and launch spec: my context had no driver launch code.
- grep and ls for the park and loop code: my context did not show how the LLM driver waits. The grep returned only file names.
- grep for the `ParkMarker` users and the driver stencil: needed to locate the driver's instructions.
- grep of `shed-template-driver.md`: needed the driver's turn and background-job behaviour.
- `start.go` help text and the driver default in `template.yaml`: needed to know whether the LLM driver is the default.
