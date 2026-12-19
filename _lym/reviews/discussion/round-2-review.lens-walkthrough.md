```yaml
lens: walkthrough
outcome: reported
```

My lens was walkthrough: I ran each decision's mechanism on one concrete case. I found one BLOCKING gap, in D9.

**Walkthrough list**
- **D1:** case is the catch-up fetch-failure kind (catchupflow empty-object table, `catchupflow_integration_test.go:425-462`). The call site maps the error to a package kind, the rows cover the kinds, and one hub case proves the mapping. Purpose met.
- **D2:** case is `newFakeReceiver` (`run_test.go:64`) moving to the tier0 `rig_test.go`, used by `TestBattenDriverDeps` and the D3 wiring test. Purpose met.
- **D3:** case is `preDriveCheck` (`arm.go:860`). The rule moves to D1, and the one tier0 wiring case asserts that `battenCLI` acts on the answer. No tier1 flow is needed. Purpose met.
- **D4:** case is `stallchain_test.go:20` and `knockoff_relay_test.go:34`. Both call `tiergate.Require(t, 1)`, and grep shows no exec, gitkit or hubforge in either. Purpose met.
- **D5:** case is the catchupflow empty-object table. Its in-loop `copyRegistered` at `:447` becomes rows plus one hub case, so the D10 per-row count falls. Purpose met.
- **D6 and D7:** no mechanism to run beyond the clause match. Held.
- **D8:** no mechanism to run. Held.
- **D9, zero-value field:** `dobbydeps.go:445` builds `Deps{}` without the field, so a zero value waits `lock.ProbeGrace`, matching `loop.go:392` today. Purpose met.
- **D9, release steps (re-exec takes a released lock; pid with no ticks gains ticks):** hold about 100 ms, `ReexecLockWait` 400 ms, fresh-start wait below the hold. If the start is misread as fresh, `Run` refuses before the release and the step fails. Purpose met, within the fixed-hold stall caveat D9 already states.
- **D9, rewrite step:** the lock is held for the whole step and the rewrite lands at about 100 ms. The re-exec read happens first, then the wait, then `postRefusedReexec` (`loop.go:729-738`) reads the other pid and posts nothing. If setup makes the start misread as fresh, `Run` returns before the rewrite and the "landed before Run returned" assertion catches it. If a stall puts the rewrite before `ReadsAsReexec` (`loop.go:365`), the start reads fresh and the step still passes; that is the stall D9 names. Purpose met.
- **D9, fresh-start refusal and the rule that a fresh start waits only the fresh-start wait:** purpose **not met** (F1).
- **D10:** case is battencli's hub-copy count. The only wrappers of `hubforge.CopyHub` and `hubforge.CopyRegistered` are `copyHub` and `copyRegistered` (`flowrig_integration_test.go:32,38`), and the only helper wrapping those is `beamHub` (`:81-83`). No other helper hides a call the count would miss. The count reaches the catchupflow loop. Purpose met.

**Findings**

- **F1 — BLOCKING, design**
  - **Location:** `_lym/discussion/decision-record.md:122-127` (D9's list of kept steps) and the D9 acceptance criterion at `:195-198`.
  - **Summary:** D9 deletes the lock-holding subtest "a record with this pid and other ticks is a fresh start refused after the probe grace without a notice" (`loop_test.go:481-499`). That subtest is the one test of the rule that a fresh start waits only the fresh-start wait, never `ReexecLockWait` (`loop.go:343`, `:392-398`). D9 keeps no step for that rule.
  - **Why the kept steps miss it:** the fresh-start refusal step holds the lock for the whole step, so swapping the two waits still refuses (after 400 ms instead of the fresh wait) and the step passes. The release steps only prove the converse: a re-exec waits the re-exec wait.
  - **Why the old test can't simply stay:** it relied on a `ReexecLockWait` of 10 minutes (`loop_test.go:485`). The D9 criterion's 500 ms cap rules that out, and D9 offers no replacement.
  - **Fix:** add a fourth step to D9's list and its criterion. A record with this pid and other ticks under a lock released after about 100 ms, with `ReexecLockWait` 400 ms and the fresh-start wait below the hold, returns `ErrDobbyRunning` with no notice. A fresh start that wrongly waited the re-exec wait would take the released lock and return nil.
  - **Evidence:** `loop_test.go:481-499`, `loop.go:392-398`, `loop.go:343`, `decision-record.md:122-135`, `decision-record.md:197`.
  - **Note:** D9's rationale at `:139` says "only the fresh-start subtest waits a production duration". Both `loop_test.go:192` and `:481` wait `lock.ProbeGrace`, so the rationale names one where there are two.

No throwaway repositories were created.

**Tool calls**
1. Grep of `hubforge.CopyHub`/`CopyRegistered` call sites and which function holds each copy-helper call in battencli tests, plus every other real-lock holder in dobbyengine tests. My context showed only catchupflow's calls and the helper definitions.
2. Grep of tier, exec, gitkit and hubforge use in `stallchain_test.go` and `knockoff_relay_test.go`. My context did not hold those two files, and D4 rests on them.
