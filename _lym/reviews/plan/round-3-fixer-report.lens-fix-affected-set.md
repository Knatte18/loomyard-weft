```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran each finding's search and checked that the fix covers every member of the set, not only the ones the review named.

Findings left unchecked: none.

No findings.

- **F19** (host writes and path-based watches under the hub root in the relay): the only site under the hub root is the `MkdirAll` and watch of the forwarding directory at `relay.go:586,590`, and the new card 22 text covers both.
  The other `MkdirAll`, `CreateTemp`, `Rename` and `Remove` sites are outside the hub root.
  The log, lock and inbox sites (`relay.go:121,280,525`, `start.go:87`, `holder.go:598-610`, `inbound.go:392`) lie in the area state directory under card 22.
  `holder.go:158` (the socket lock) and `credentials.go` are in the credential directory.
  `forwarding.go:56` is the in-area writer.
- **F17c** (paths to `spawnDaemon` from outside the area): all three callers of `seam.spawn` are named.
  - `hubDirectory.Spawn` (`hubdirectory.go:133`) is reached from `outbound.go:347` behind `Startable` (`:345`), and card 18 now covers it.
  - `cli.go:222` (`hubClient`) and `goclient.go:83` (`newGoClient`) are the client paths card 18 gives to `RootCheck`.
  - `hubGeometry` has only the callers the review listed: `cli.go:217`, `daemon.go:78` and `goclient.go:74`. None of them is the worker.

I created no throwaway repository.

Tool calls:
1. grep of host writes and watches in `internal/slackengine`: the context held only the `relay.go` excerpt and the `forwarding.go` grep.
2. grep of `spawnDaemon`, `Startable` and `hubGeometry` callers: the context had not read the creel call sites.
3. `holder.go:150-160` and the `seam.spawn` callers: needed to place the socket lock's directory and to finish the spawn-path set.
