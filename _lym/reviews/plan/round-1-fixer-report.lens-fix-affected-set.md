```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of whether this round's edits cover every member of each set-shaped finding.

Findings left unchecked: none of the set-shaped ones. F2, F5, F6 and F9 are not set-shaped.

1. **LOW**, card 9 (F11: statements of when a listener ends). The help text at `internal/gatecli/farmdoc.go:127` says "It drains before it exits: it refuses new leases and ends once its active runs have." The fix updates only `internal/farmlisten/doc.go`, so this twin omits the wait for an install. No card lists that help text; card 10 edits `runFarmListen` and `farmCmd` and only extends `gatecli/doc.go`.
2. **LOW**, card 9 (F1: statements of why a farm takes no run). `internal/gatecli/farmdoc.go:145` says the status `reason` includes "a farm that takes no run of this hub, with the cause the farm gave." A `release_down` cause comes from the listener, not the farm, so the sentence becomes false. No card lists it.
3. **LOW**, card 1 (F14: statements of what the credential directory holds). `internal/githubclient/doc.go:26` says "It holds the cache file and the Slack token file, and no tent may read it." Card 1 adds the release key to the `lymdirs` comments and the PATTERN file, but leaves this third statement listing token files only.
4. **LOW**, card 5 (F13: overview statements about machine verbs). `docs/overview.md:399`, the `internal/machinecli/` tree line, lists the package's commands (`lym machine name`, `start`, `setup`). Card 5 adds the release verbs only to the machine verbs paragraph.

Nothing further found for F4 (`tools/deploy` already has `testmain_test.go`), F7, F8, F10 or F12.

No throwaway repositories created.

Tool calls, each needed because my context lacked the text:
- grep for credential-directory statements across `internal`, `pattern` and `docs` (F14's set).
- grep for important-kinds and listener-end statements (F7 and F11).
- grep for lists of the quarry verbs (F12 and F13).
- grep for `DownReason`, `newRelay` and "takes no run" (F1).
- read of `farmdoc.go`, `githubclient/doc.go`, the overview tree lines and the `tools/deploy` listing, to confirm the candidates.
