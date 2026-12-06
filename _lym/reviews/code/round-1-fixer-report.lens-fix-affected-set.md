```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: I reran the F3 search for text saying a narrowed session starts only its own pair's pusher, and checked the F2 and F4 sets against context.

No findings.

- **F3:** Every statement of the rule now says "and the board's": `internal/runpusher/start.go:67`, `internal/runpusher/doc.go:26`, `pattern/PATTERN-pair-remote.md:25`, `docs/overview.md:1115` and the comment in `internal/tendercli/deps.go:140`.
- **F3, other docs:** No other doc or comment in `peers.go`, `PATTERN.md`, `PATTERN-closed-area.md` or `docs/area-contract.md` restates the narrower rule.
- **F2/F4:** `PushPair`, `PushOwed` and `PushPrimeRecords` carry the narrowed guard and `SyncBoardIfOwed` needs none, which my context shows.
- **F5:** The two push-seam docs in `report.go` and the `spawnOwed` doc in `resume.go` all carry the `ErrSpawnSkipped` contract.
- **Left unchecked:** I did not rerun F1's set, that is, every `RefuseHubDaemonFromNarrowedSession` site. My context shows `pair.go` lines 152 and 422 and `farmssh.go`, which the fixer's grep already covered.

Tool calls:
1. grep of go and md files for "only its own pair's" wording, to confirm no stale statement of the rule remains; my context held only the files the fixer read.
2. grep of `peers.go`, `PATTERN.md`, `PATTERN-closed-area.md` and `docs/area-contract.md` for narrowed-pusher statements, files my context never read.

Throwaway repositories created: none.
