```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F12 and F13 changes to card 7.

Findings left unchecked: none.

1. **MEDIUM**: card 7, the added "a 5-second `LockWait`" and the rewritten `TestViewServe_HoldsOneServerAndEndsIdle` paragraph ("however long the second serve waits for the lock").
   The test still waits out a production duration.
   - The second `lym view serve` is the built binary, and it is refused only after the full 5 s production `LockWait`.
   - `--idle-bound` is the only override the card gives.
   - `pattern/PATTERN-test-speed.md` says "No test in any tier waits out a production duration", and that a production timeout a test would otherwise wait out is a field or a parameter.
   - F13's fix removes the race and hang on that wait, but not the wait itself.

F12 is fully covered:
- `serve` is the only process in this part that re-execs.
- The root `PersistentPreRunE` lines I read (`cmd/lym/main.go:235-285`) show no background child that the reap would race. I did not read the installers they call.

For F13, the grep of cards 1, 2, 3 and 8 found no other test that depends on a server's real-time bounds. Card 5's `TestRun`, already in context, uses a fake clock.

Tool calls:
- Grep of plan cards 1, 2, 3 and 8 for timing and re-exec text: those cards were not in my context.
- Read `cmd/lym/main.go:232-311`: the root pre-run, which runs before `serve`, was not in my context.
