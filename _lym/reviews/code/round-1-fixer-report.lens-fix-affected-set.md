```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set-premise searches for F8, F7, F1, F3, F4 and F5 and check the fix covers every member.

**MEDIUM: a sibling doc comment is stale (F4's premise, which the fix did not carry to every site)**
- Changed text: `_lym/landing/summary.md` now says `lym beam status` batch lines gain the card count and an unknown `-` token cell.
- Stale twin: `internal/beamcli/doc.go:235` still reads "A run at the implementer row shows how many batches are done and left, then each batch's state, time and cards."
- It describes the same output (`beamcli/status.go:111` builds `NewDobbyRunCells`), so it omits the card count and token cell the change adds.

**Searches that found no further members**
- F8: no `Merriam` label is left in `internal/battencli` or `internal/beamcli`. The only hits are `overviewweave.go:28` (now `master`) and its use at line 316. The overview test row's padding was updated with the label.
- F7: the only callers of `sessions.read` are `overview.go:547` (`weaverLive`) and `overview.go:555` (`websterLive`). Nothing else passes a `live` list.
- F1 and F3: no leftover references to `batchForks`, `recoveryOutcome` or `countingTranscripts`. `weaverAgents` and `websterAgents` are called only from `overview.go` and the new test.
- F5: the other two passages describing the batch lines (`docs/overview.md:875` and the help text at `overview.go:829`) already name the tokens and agents.

**Not checked:** I did not search for other tests that read the removed `TestWeaverAgents`/`TestWebsterAgents` names. I also did not check `docs/research`, which holds recordings and measurements, not live docs.

Calls made:
1. Bash grep for `Merriam`, the `weaveMasterLabel` uses, the `read`/`weaverAgents`/`websterAgents` callers and leftovers, and stale batch-line prose, across `internal`, `docs` and the summary. My context holds only the files the fixer touched.
2. Bash grep for "done and left" across `docs` and `internal`, to find any other passage describing the batch lines.

No throwaway repositories created.
