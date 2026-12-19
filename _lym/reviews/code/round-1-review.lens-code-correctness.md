```yaml
lens: code-correctness
outcome: reported
```

My lens is code-correctness: I ran each function and branch the diff adds or changes through concrete inputs.

**The list: each function or branch, the case I ran, correct or not**

- **`mergeUsage`, stored-window keep test** (`accountstore.go:127-131`)
  - **Reported failure** (stored `five_hour` resets 2026-12-10, `parseUsageAnswer` reading on 2026-12-19 with `five_hour` null and `seven_day` at ReadAt=now): readAt ends up after the reset, so `five_hour` is dropped. `forecastAccount` then sets `lacking` (`forecast.go:225`) and `windowFactText` prints "absent". Correct.
  - **Reading with no ReadAt** (readAt=0, as the `writeUsage` calls in `accountverbs_test.go` have): every stored window with ResetsAt &gt; 0 is kept, which matches the old rule. Correct.
  - **Stored window with ResetsAt 0**: any reading that lacks it drops it. That is harmless. Correct.
  - **Boundary ResetsAt == readAt**: the strict `&gt;` drops the window, and the comment's "at or before" says the same. The window has reset by then, so nothing is lost. Correct.
  - **Stored window lacked but reset still ahead** (plan loses `five_hour` mid-window): the window is kept until a reading taken after its reset. For up to five hours the pick and the fallback cap weigh it as a real figure. Once the reset passes but before the next reading, `forecastAccount` counts it 0% used and fresh, and the listing shows `0% used, resets &lt;past&gt;` with no "absent". That is the reported symptom, bounded to one window plus the time to the next stale-triggered reading. The behaviour works but narrows the Scope's "drop the stored one" (finding 1).
  - **Lacked `seven_day`** with `five_hour` present: same logic, kept up to seven days until its reset passes. Correct under the stated rule.
  - **Merged record left with no windows**: cannot happen. A reading with no windows is never merged (`selfreading.go:103-105`, `parseStatusLine` returns false), and every read window lands in merged either as itself or as the stored window with the same name. Correct.
  - **`takeHubReading`**: stored windows are empty, so nothing is dropped. Correct.
  - **Per-window replace loop**: the diff leaves it unchanged, and it runs on `merged`, so a dropped name re-enters only from read. Correct.
- **Downstream readers once a window disappears**:
  - `forecastAccount` sets `lacking` only when `len(usage.Windows) &gt; 0`.
  - `accountUsageOf` skips the forecast for a lacking window.
  - `accountreserve.go:148` and `pickorder.go:72/77/108` skip lacking windows.
  - `readingStale` iterates whatever windows remain.

  All correct.
- **Plan whose next window has not started** (null in the answer, stored reset passed): the window is dropped and the listing shows "absent, the account's plan has no such window" until a reading carries it again. It binds nothing, the same as a reset window at 0%. The code is correct, but the displayed reason is false in that case (finding 2).
- **`writeExecutable` under `syscall.ForkLock.RLock`** (`envfile_integration_test.go:33-35`): holding RLock across open, write and close keeps `forkExec`'s write lock from forking a child that inherits the write fd before exec. That is the cause of "text file busy", and `lymbin.go:296-298` uses the same precedent. The error is checked after the unlock. Correct for the stub it now covers (`hookcmd_integration_test.go:573`), but other stub writers keep the same exposure (finding 3).

**Findings**

1. **LOW, design.** `internal/shuttleengine/claudeengine/accountstore.go:129`: a stored window the fresh reading lacks is kept while its reset is ahead. The pick and the fallback cap therefore go on weighing a figure for a window the plan has dropped, for up to the window's length. After the reset and before the next reading, the listing still shows `0% used, resets &lt;past&gt;` instead of "absent". Evidence: `accountstore.go:127-131` and `forecast.go:224-228`.
2. **LOW, consistency.** `internal/shuttleengine/claudeengine/accountadmit.go:133`: a window dropped because its next window has not started reads "absent, the account's plan has no such window", which is false for that cause. The diff makes this state reachable, and the `mergeUsage` comment (`accountstore.go:118-119`) itself names "its next window has not started" as a cause.
3. **LOW, design.** `internal/shuttleengine/claudeengine/hookcmd_integration_test.go:194, 265, 269`: three more executable stubs are written with plain `os.WriteFile` inside parallel subtests and then exec'd, so they can fail with "text file busy" the same way the fixed stub did:
   - the `date` stub at line 194, in the parallel subtest `failing_date_still_appends_the_payload_with_no_time`;
   - the `turnhook` and `lym` stubs at lines 265 and 269, written by `newTurnHookFixture`, which runs after `t.Parallel()` at lines 332/334, 389/391 and 439/441.

   The two top-level writes at lines 625 and 693 run before `t.Parallel()`, so they are not exposed.

I created no throwaway repositories.

Tool calls:
1. Grepped `hookcmd_integration_test.go` for `newTurnHookFixture` call sites and their `t.Parallel` context. My context showed the fixture but not whether its callers run in parallel.
