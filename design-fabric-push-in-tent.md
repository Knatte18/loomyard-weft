# A fabric commit inside a tent spawns a pusher that dies with the tent

`fabric-push-in-tent` · Note · enhancement

## What was seen

`fabricengine.SpawnDetachedPush`, which a fabric commit and a status push call, starts a detached pusher with no check for a tent.
A lym verb a tented agent runs that commits records through fabric so starts a pusher inside the tent, where it ends with the session.
The board and run pushers already start none inside a tent (`tenting.Inside`) and leave the start to the dobby tick.

## Idea

Give `SpawnDetachedPush` the same check: return nil inside a tent, so the dobby tick or the next unconfined push carries the commits.
`internal/tenting` imports nothing above fabric, so fabricengine may import it; the test fits a fabric broad flow test.