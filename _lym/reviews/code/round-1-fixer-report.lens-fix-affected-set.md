```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Findings I rechecked, each against the whole tree:
- **F1:** Nothing but `lymdirs.FarmFetchPrefix` holds the `.fetch-` literal. The `.fetch` hits in `internal/fabricengine/clone.go` are git config keys, which have nothing to do with this.
- **F3 and F4:** No stale phrase remains. The old "keeps its pairing until it is stopped and started again" and "after the server's mode word" wordings are gone, and `awaitLock` has no remaining references. The one hit for "before it is told anything" is the rewritten F4 line.
- **F5:** `handoff.go` is now on the declared list and in `PATTERN-daemon-wakeups.md`. `internal/farmlisten/socket.go:52` also has a blocking `Accept()` outside the list, but it has no timed wake and is not in this change set, so I leave it out. `internal/gatecli/cardfixer.go:60` is an unrelated wall-clock `Sleep`.

Tool calls:
1. Grep for `.fetch-`, wait and loop primitives in the farm packages, and the stale doc phrases. My context lacked the whole-tree view for these set premises.
2. Grep of `socket.go` and `cardfixer.go`, plus a `git log` on `socket.go`. This was to see whether the unlisted loops were new, since my context did not show them.
