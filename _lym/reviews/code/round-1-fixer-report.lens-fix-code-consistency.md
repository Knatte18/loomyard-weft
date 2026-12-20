```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings (lens fix-code-consistency).

Finding sets left unchecked: none for F2, F3, F5 and F7–F10. F6 changed nothing, and F1 and F4 were not the fixer's.

1. **MEDIUM**: `internal/loomcli/pusher.go`, the `runPusherInProcess` doc as reworded for F10. Its neighbour, the `pusherNetworkContext` doc, was left saying the opposite for the board.
   - `pusherNetworkContext` says it returns "ctx carrying the pause gate the push calls of the pusher of t go through inside a host. The board's gate holds under a pause of the hub".
   - The new text says the board's push goes through the host's gate. `Board.PusherSync` takes no context, so for the board no push call goes through the carried gate. The gate is only read, by `PauseHolds`.

2. **LOW**: `internal/runpusher/doc.go:35`, the F7 change. Its twin in the file header at `internal/runpusher/start.go:1` still says "starts a worktree's pusher as a detached process when the start conditions hold". In a hosting process, that start runs a goroutine.

3. **LOW**: `_lym/landing/summary.md`, `## Tests`, affected by the F3 change. The section lists the change's new test coverage but omits the new `HostedGateHoldsTheBoardAloneUnderAHubPause` subtest of `TestPusher_SeamsOverAHubWithOnePair`. That subtest is now what covers the hosted pusher's pause split.

The other sets agree:
- **F8:** the other board-doc mentions say "starts the board's pusher", which holds for both forms.
- **F10:** `internal/loomcli/doc.go:360-361`, the pusher help's pause line and the description's design bullet match the new wording.
- **F9:** the restored help sentence and the shortened dobby sentence read correctly in place.

Tool calls:
- `git grep` for pause and gate wording about the board pusher: my context lacked the other sites that state F10's claim.
- `git grep` for wording that calls the pusher a process or says who starts it: my context lacked the full F7 and F8 sets.

I created no throwaway repositories.
