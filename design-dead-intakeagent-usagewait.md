# intakeagent.Shuttle.UsageLimitWaitWithin has no caller outside tests

`dead-intakeagent-usagewait` · Note · enhancement, board, shuttle

Depends on: [`dobby-intake-triage`](design-dobby-intake-triage.md)

## Seen (2026-12-02)

Upkeep test `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` (`cmd/lym/testonlycode_linux_test.go`) names `internal/intakeagent.Shuttle.UsageLimitWaitWithin` (`internal/intakeagent/shuttle.go:44`) as reached by no main package.

## Idea

Remove it with the tests that test only it, or give it its first caller. `dobby-intake-triage` (T5) concludes the intake agent and may supply that caller; check it before removing.
