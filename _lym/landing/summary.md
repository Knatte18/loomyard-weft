# Make the concurrent-sends test's gated re-prompt case deterministic

`TestRun_Send_ConcurrentSendsTypeInSequence/a_send_beside_a_gated_re-prompt` failed from time to time with:

```
Send(notice) error: shuttle: the session is not idle: strand "strand-1": the run's gate is evaluating the writer's output, a gate fixer included; retry once the gate has finished
```

The subtest started the notice `Run.Send` from a goroutine at an arbitrary moment beside the gated `Wait`.
When that send reached its gate-hold check while `evaluateGate` held the gate-hold file, the send was refused as busy, so only the re-prompt got typed.
That refusal is the intended behaviour: a line from outside must not reach a writer while one of its gate entries runs.
The only in-process caller that sends concurrently, the seat engine's notice sender, already retries `ErrSessionBusy`.
The defect was the test's timing, and no production code changes.

## What changed

All changes are in `internal/shuttleengine/run_test.go`:

- `paneReed` takes an optional `onFirstKey` hook that runs once, as the first key is sent.
- `gatedRunWithNotice` starts the notice `Send` from that hook, inside the re-prompt's typing.
  The re-prompt holds the run's send lock there and the first gate evaluation has already ended,
  so the notice always waits for the lock and types after the re-prompt.
- The writer's second turn end is appended only after the notice `Send` returns,
  so the gate's second evaluation never holds the session while the notice is checked.
- A notice that never started cannot block the run: the test then fails on its assertions instead of hanging.
- The subtest now asserts the order outright: re-prompt first, notice second.

## Design decisions

- The fix is in the test, not in `Run.Send`.
  Making `Send` wait out a gate hold would make an in-process sender block for as long as a gate fixer runs, and the seat notice sender's retry already handles the busy answer.
- Because this entry fixes no product defect, its changed test passes on the merge base by design.

## Merge danger

**Door:** two-way
**Blast radius:** tests
