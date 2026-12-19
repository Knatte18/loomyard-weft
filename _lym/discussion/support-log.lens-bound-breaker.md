```yaml
lens: bound-breaker
outcome: reported
```

**Bound-breaker report — test-cut-shed decision record**

I broke four of the record's claims: one is a factual error about the ratchet, one is two decisions that contradict each other, one is a measurement that may never run, and one is a rule home that does not fit. Two of the four (2 and 3) are MEDIUM, the ratchet error is MEDIUM or LOW (still open, see finding 1), and the rule home is LOW.

1. **MEDIUM or LOW — D2 and its Review acceptance criterion: "lowered to its new length" is wrong for a file that drops under the cap.**
   - `cmd/lym/filelength_test.go` `fileLengthFailures` fails a listed file that is "within the %d-line cap; remove its ratchet entry". It does not ask for the entry to be lowered.
   - `internal/sheddriver/drive.go` is listed at 1035 lines. Moving any rule of more than 35 lines out of it takes it under 1000. At that point the entry must be removed, and lowering it fails the test.
   - The decision and its criterion should say "lowered, or removed once the file is within the cap".
   - The severity is open: I could not count how many lines the D2 moves take out of `drive.go`. If they stay at 35 or fewer, the file stays over the cap and "lowered" holds, so this is LOW. If they go past 35, a plan that follows the text fails the gate, so it is MEDIUM.

2. **MEDIUM — D4 and D5 contradict each other on the `shedengine` tier1 takeover tests.**
   - D4 says "`tier1`: one takeover flow over a real hub".
   - D5 keeps three separate top-level tests in `internal/shedengine/takeoverrun_integration_test.go`:
     - `TestRejectedRecordsPush_ReadsTheTakeover`
     - `TestReturnToPreviousTransition`
     - `TestTakeOverRun_KeepsTheStatusFileBytes`
   - One flow cannot keep three top-level names. The record also does not say where `TestOriginParentRunStatus_ReadsTheTakeover` and `TestUpstreamRunUnfinished` fold, whether into the cited tests as rows or into a separate flow.
   - This is where most of the 3034 tier1 git calls come from, so D6's "after ≤ before" depends on how this is settled.

3. **MEDIUM — D7: the before and after measurements may not reach the packages.**
   - `internal/gatecli/counters.go` adds a package's cost only "outside a cached result". A whole-package tier1 call over unchanged packages can come back from Go's test cache, which prints no new cost line.
   - The latest `package_costs` row would then be an older run's, or there would be none. The record already notes that the latest row's run "is of unknown source".
   - D7 names the command but gives no evidence that it ran the tests. It needs something like requiring the `package_costs` measured time to be later than the call's start, or a run with the cache off.
   - The rubric flags exactly this case: "a prescribed measurement with no proof it reaches the changed path".

4. **LOW — D2 `sheddriver`: the settle cases do not all fit as rows of `decideDrive`.**
   - `decideDrive` takes a `driveFacts` value that is already computed, with `RepairCount`, `HandedOver`, `LymSettles` and the other fields filled before the call.
   - The wake-stamp and repair-count settle cases (eleven against five minutes) are decided where those facts are computed, in `repairCount` and `lastRestepAt`, not inside `decideDrive`.
   - So those cases belong as rows of the existing pure functions. D2's "or a new pure function beside it" invites duplicating them.

**Claims attacked**

| Claim | Result |
|---|---|
| D1 acceptance: fewer test lines and tests per package | held |
| D2 bound: the pure function returns only a decision value, and the seam allowlists are untouched (a new file with no new imports) | held |
| D2 ratchet "lowered" | broken (finding 1) |
| D2 `sheddriver` rows over `decideDrive` | partly broken (finding 4) |
| D3 bound: no new stand-in, `shedfake` used as it is, consistent with Scope | held |
| D4 against D5 on takeover | broken (finding 2) |
| D5: keeps the `PATTERN-shed-driver` file citations (`step_test.go`, `steprecord_test.go`) even though D4's verb table may live in another file | held, as long as the envelope checks stay in those files |
| D5: the loop process-tree cases fold into one table | held as a fold; the tests use different helper kinds (helper roles and a shell keeper), so the table is mixed, which is acceptable |
| D5: the failed-write tests are kept at tier1 | held |
| D6: no baseline raise, tier1 counts at most the before figures | held as a bound, but its proof depends on D7 (finding 3) |
| D7 measurement | broken (finding 3) |
| Open risk: the per-package test count from `test-growth-guard` | held; a folded table adds one static `t.Run` call, not one per row |
| Constraint table figures | held; they match the commands I ran |

**Tool calls I made**

1. Grepped `driveFacts` and the `decideDrive` call site in `internal/sheddriver/`, to see what the function takes; the context had only its name.
2. Grepped the rule and failure messages in `cmd/lym/filelength_test.go`, plus the test names in the takeover file; the context had only the ratchet entries.
3. Grepped `internal/gatecli` for how cached results affect cost lines; the context had only `lym gate report`'s help text.
