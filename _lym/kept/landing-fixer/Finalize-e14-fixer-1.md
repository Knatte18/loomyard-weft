verdict: fixed

## Parent changes

## Fixes

- 3628f8f3a — `TestPrompt` in `internal/shedarbiter` still looked for the budget rules in the arbiter prompt, which the task moved into the run-calls spec that `lym loom call-rules` prints; the test now checks their order in that spec and checks that the prompt names the verb (tier 2 `./internal/shedarbiter`: 144 passed, 0 failed).
