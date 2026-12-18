```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fix carried out (F1, F2, F4, plus the F3 parts taken as proposed).

1. **LOW: F2 halt exits, `unrunFarmSkips(...)` in `rerunAfterFarm` and `rerunOnPeer`.** The closing line can point at skip lines that were never printed.
   - Case: the first farm attempt passes with unmovable skips, then `acquireSlot` gets no lease, or `placeTier` returns no farm.
   - Both halts return before `line` or `rerun.line` is printed, and `e.report` never ran for the farm attempt.
   - `farmSkipTally.line()` still ends with "way forward: run them as the skip lines above say", but no line above names those tests or a way to run them.

2. **LOW: F2's carry of the farm's count, new field `farmRerun.farmSkipped`.** The peer rerun still loses the first attempt's count on some exits.
   - It is read only at the two halt returns in `rerunOnPeer`.
   - A peer rerun that ends in `result.refusal` (`runFarm`, the `e.report` right after the fallback check) reports with no `farmSkips`.
   - A rerun with `noVerdict != ""`, or a cancelled one (`after != nil` branch), reports only its own `toolSkips`, which are normally empty.
   - In each case the closing line is missing or too low, although the first attempt's skipped tests ran on neither machine. This is the peer-path twin of what F2 describes for the local rerun.

3. **LOW: F3 proposal, `farmSkipsRanHere` "set by rerunAfterFarm after its attempt runs" and on `runSkippedHere`'s success path.** An attempt that ran is not the same as the farm-skipped tests having run.
   - Case: the farm skips `TestX`, then the local run fails to compile or times out before reaching it.
   - `toolSkips` is then empty, so `unrun` is 0 and the closing line says "every one of them ran on this machine".
   - The code before this fix counted it the same way (`min(len(r.toolSkips), …)`), so the fix did not make it worse. The new doc comment on `farmSkipTally` ("only those that skipped here too did not run") states something the code does not guarantee.

I found no breaking case for F1's proposed failure or for F4's sentence.

Tool calls: none.
