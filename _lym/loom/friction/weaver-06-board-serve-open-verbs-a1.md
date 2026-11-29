Card 6 (board-serve-open-verbs): the first card gate passed, but the batch gate failed on the spawn-observability guard.

`cmd/lym/spawnobservability_test.go` checks each production file that calls `exec.Command`, one file at a time: it must import `internal/logger`. The card put the opener's `exec.Command` in the per-platform `opener_linux.go` and `opener_windows.go`, which import nothing from logger, so the guard failed on both. The fix was to move the spawn log into each platform file. The card's gate does not run that guard, only the batch gate does.

Also: `hubforge.CopyHub` refuses a shape that carries pairs outside `Shapes()`. A tier1 test with a task pair must use `hubforge.NewHub` followed by `hubforge.AddPair`.
