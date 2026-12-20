Fixed both listed failures, in `internal/loomcli/pusher_test.go`, committed as `fix: expect the network context on the pusher's records pushes`:

- `TestPusherDeps/APairPushesItsPairForItsSlugInsideThePair`
- `TestPusherDeps/ThePrimePushesItsOwnRecordsNamingNoRun`

The records push now carries the network context that `pusherDeps` receives, and the expected calls omitted it.
Each expected call now names that context, so the assertions are no looser.
No product code changed.

`lym gate test ./internal/loomcli` and `lym gate test --gate darn-write` pass.
Nothing was left unfixed.
