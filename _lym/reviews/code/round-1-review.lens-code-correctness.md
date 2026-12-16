```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the functions and branches the diff changes, read-only.

## Cases run

| Function or branch | Case | Result |
|---|---|---|
| `RenderVerifyGateFindings` | Any report | Correct. The output is byte-identical to the old text: way forward, newline, evaluation line, newline, failure text. |
| `RenderVerifyGateFailure` | Zero report | Gives "exited with code 0 and named no failing test". No caller passes a zero report. Correct. |
| `RenderVerifyGateFailure`, `Entry` and `Hang` branches | Reached through `spentFixersCause` | Unreachable. Weaver's `runVerify` and `failureReport` never set `Entry`, `Hang` or `WatchdogWindow`. No defect. |
| `runVerify`, passed or halted | `Report` stays the zero value | Correct. `finishRun` returns or breaks before it reads `Report`. |
| `runVerify`, write or hint error | Returns the error with an empty outcome | Correct. `finishRun` stops on the error. |
| `spentFixersCause` | Nil `Failures` | Correct. `slices.Clone(nil)` is nil and the loop is empty. |
| `spentFixersCause` | Non-empty `Failures` | Correct. The clone keeps the caller's tails intact. |
| `spentFixersCause` | Dirty tree | Correct. It lists the paths, and there is no log to name. |
| `spentFixersCause` | Timeout | Correct. It gives the timeout sentence and the log path without the tail. |
| `spentFixersCause` | Opaque failure | Correct. It gives the exit code and the log path without the tail. |
| `spentFixersCause` then `truncateCause` | One identity, short hint | Correct. |
| `spentFixersCause` then `truncateCause` | Several identities, long card hint | **Incorrect, finding 1.** |
| `finishRun`, spent branch | First entry, 3 rungs, all fixers done | Correct: "3 ran". |
| `finishRun`, spent branch | Re-entry that fails again | Correct: one last-rung fixer, then "4 ran". |
| `finishRun`, spent branch | A lost fixer that was retried | Correct: both started and both count. |
| `finishRun`, spent branch | A fixer whose spawn failed, then a re-step | **Incorrect, finding 2.** |
| `finishRun`, spent branch | Empty ladder | Unreachable. `Run` has a `len(deps.Ladder) == 0` case, and `ResolveLadder` refuses an empty ladder. |
| `verifyStop`, state save fails | The error text is appended to the cause | The error is reported, not swallowed. The suffix takes space from the same 600-byte bound, as it did before the diff. |

## Findings

**1. MEDIUM, design, `internal/weaverengine/verify.go:254` (`spentFixersCause`)**

Summary: a failure with several identities and a long card hint can still lose the log path and most identities to the clip, although the doc comment says they outlast it.

- `stopReason` passes the cause through `clipBytes`, which keeps the first 300 and the last 300 bytes of a text over 600 (`run.go:54`, `run.go:785-799`).
- `RenderVerifyGateFailure` writes the hint line after the log location (`verifyreport.go:214-220`), so the hint takes up the kept tail.
- The hint's fixed text is 47 bytes, and "Full log: " with a path in this worktree is about 110 bytes. That leaves about 140 bytes for labels. Roughly six batch labels of 25 bytes push the start of the log path into the dropped middle.
- The opening takes about 90 of the 300 head bytes, so only the first two or three identities survive there.
- The goal asks to keep the failing identities and the log location. The comment at `verify.go:253` claims both survive.
- Clearing `report.Hint` does not fix it alone: the renderer would then print "No recorded card touched a failing package.", which would be false.
- The existing test has one identity and no matching card, so it does not reach this case.

I worked this out from the code and did not run it.

**2. LOW, design, `internal/weaverengine/run.go:835`**

Summary: `len(st.Fixers)` also counts a fixer that never started, so "(<n> ran)" can be too high.

- `finishRun` appends the fixer and saves the state before `runFixer` spawns it (`run.go:844-848`).
- If `SpawnOrAttach` fails, the row stops with that record saved.
- On the re-step, `resumeFixers` finds no strand record, probes by reply path and marks the fixer lost (`resume.go:215-245`). It stays in `st.Fixers`.
- Three fixers that ran plus one failed spawn then read "4 ran". The comment at `verify.go:252` says the count is of fixers "the run has started".
- A nil `Record` does not prove that a fixer never ran, because a crash between the spawn and the save leaves the same state. Wording the count as attempts would hold in both cases.

## Tool calls

1. Grep for `VerifyDir`, the verify log naming and the empty-ladder handling. My context lacked the log path's shape and whether an empty ladder can reach the spent branch.
2. Listing of `.lym/verify` and a search for batch slug code. My context lacked the real log file names, needed for the byte count. The slug search found nothing, so the 25-byte label length is my estimate.

I created no throwaway repository.
