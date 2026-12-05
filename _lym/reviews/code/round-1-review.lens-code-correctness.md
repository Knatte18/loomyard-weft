```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens on the `session-ends` poll change in `internal/testkit/tmuxrec/scenarios_test.go`.

**Cases run**

1. **The listing call fails inside `reading`** (`scenarios_test.go:32-35`). `Err` is set, and `Listed` and `Strands` are nil. Both `len(...) == 1` checks are false, so the loop calls `w.wait()` and polls again. If every poll fails this way, the `Fatalf` at :157 prints `last` with its `Err`. Correct.
2. **The listing succeeds and `Status()` fails** (:38-41). `Listed` has one entry and `Strands` is nil. The `len(last.Strands) == 1` check is false, so the loop keeps polling. Correct.
3. **The race: the listing reads the strand live, then the process ends, then the status reads it dead.** Before the change, the loop stopped on this reading and kept it, and `checkListingAgrees` (:82) then failed. Now `!last.Listed[0].Live` is false, so the loop polls again. The next reading lists the panes after the end, so both read the strand dead. The loop stops on a reading where the two agree. Correct: this is the defect being fixed.
4. **Both reads see the strand dead on the first poll.** The loop stops at once, as it did before. Correct.
5. **The listing reads dead and the status reads live.** This can't happen. The status is read after the listing, and a killed pane process doesn't come back alive under remain-on-exit. If it did happen, the loop would keep polling, so it is safe. Correct.
6. **Replay over the stored `session-ends.json`.** The stored `ended` reading has both reads dead (testdata:1643-1654). Old and new code stop on the same reading after the same number of reads. `Replay.answer` (`tmuxrec.go:399-422`) answers reads in order, so `Unanswered` and `Remaining` stay empty and the readings match. Correct.
7. **The poll runs out (`paneEndPolls = 50`) with the status dead and the listing still live.** The test fails at :157 with "no reading found the strand dead…; last = %+v". The status did read the strand dead, so the message's wording no longer describes this case exactly. `last` still shows both values. Minor; see finding 1.
8. **The `started` and `stopped` readings** (:138, :163). `started` follows a successful `StartSession`, and nothing ends the process before it. `stopped` follows a synchronous `StopStrand`. Neither reading has a pane end in flight while it reads, so neither can straddle one. Correct.

**Findings**

1. NIT, design, `internal/testkit/tmuxrec/scenarios_test.go:157`. When the poll runs out, the failure says "no reading found the strand dead". Under the new condition it also fires when reed's status read the strand dead but the listing never did, so the text no longer names what wasn't seen. Something like "no reading found the strand dead in both the listing and the status" would. Evidence: the condition at `scenarios_test.go:150` and the message at :157.

No throwaway repositories created.

Tool calls: none.
