```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the review proposals the fixer carried out as proposed.

1. **LOW**, `14-batten-tier0-rig-wiring.md`, the `HubSlots` wiring case ("the helpers that hub needs moving into `rig_test.go`").
   - F8's `HubSlots` case needs `writeBoardHub`, which is declared at `internal/battencli/startguard_test.go:471`, not in `hubslots_test.go`.
   - The card's `**Move:**` list does not name it, and card 17 lists `startguard_test.go` for deletions.
   - The prose asks for a move that the card's target list omits, the same kind of gap F15 raised. Fix: add `internal/battencli#writeBoardHub` under `**Move:**`.

2. **LOW**, `09-dobby-loop-daily-flows.md`, step 6 as rewritten from F12.
   - The card says each step is "a subtest over its own harness".
   - Step 6 now asserts "two ticks in all" for the burst, a sleep that owes the next tick a full pass "and the one after none" (three ticks), and a failed re-exec after which the loop goes on.
   - These cannot hold over one `newLoopHarness`; today they are three harnesses with 2, 3 and 3 ticks (`loop_test.go:262`, `:281`, `:549`).
   - Step 6 should say it has one sub-subtest per behaviour, each over its own harness.

I built no breaking case for the other proposals carried out as proposed. I checked that card 8's added catch-up step can be driven: `tick` calls `d.catchUp`, which raises `catchUpSuccesses` (`loop.go:879`, `catchupwait.go:151`).

Tool calls:
- grep for `writeBoardHub`, the daily-job harness declarations and the catch-up call sites: my context lacked where `writeBoardHub` is declared and what drives a catch-up.
- read of `catchupwait.go`, `tick` and `newArchiveTagExpiryHarness`: my context lacked these bodies.

No throwaway repositories created.
