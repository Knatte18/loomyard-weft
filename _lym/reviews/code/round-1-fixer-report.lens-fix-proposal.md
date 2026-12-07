```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals the fix carried out as proposed (F1, F2, F4, F6; F5 was changed, so it is excluded).

**MEDIUM: F2, `carryNudge` and its doc ("kept while the child runs at the row visit it was sent at"), plus the matching "records a lym-settle" text in `doc.go` and `docs/overview.md`**

The proposal assumes a stall's `Place` is the child's current visit, but a carried idle stall can hold an older one.

- `readRunningStalls`' `add` matches a recorded stall by kind and key, and keeps its recorded `Place` (`internal/dobbyengine/runstall.go:164-169`).
- The idle key is `idle-<row>-<idleSince>`, with no history length (`runstall.go:183`).
- Suppose `HistoryLen` grows on the same row while the agent stays quiet. The stall keeps the old place, and `nudgeFirst` stores `Place: stall.Place`.
- On the next probe tick, `stallPlace(child) != nudge.Place` with `HandedAt` zero. `carryNudge` records a `lym-settle` although nothing moved after that nudge, then drops it.
- `chaseStall` then sends another nudge with the same old place, and this repeats every probe tick for as long as the stall stands. The stall never reaches a piecer or the orch.

The commit under review had the same `left` test, so the fix did not introduce this. It does leave F2's premise (a false settle) open on this path.

I did not establish that history can grow on the same row without moving `idleSince`.

A likely fix is to set the nudge's `Place` from `stallPlace(stop.reading)` at send time instead of from `stall.Place`.

F1, F4 and F6: no findings.

Calls made (no throwaway repositories created):
1. `grep` on `internal/dobbyengine/runstall.go`: to find how running stalls are carried, which my context did not show.
2. `Read` of `runstall.go:146-217`: to confirm the carried `Place` and the idle key, which my context did not show.
