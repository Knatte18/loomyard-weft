```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of commit `bce91d13d` (the F1 fix) against its surroundings.

- **LOW**, `internal/dobbyengine/doc.go` catch-up bullets and `internal/battencli/catchup.go#noticeDetached`, against `_lym/landing/summary.md`: the change description doesn't mention that a `lym batten run` pass now posts its own detach notice. It says only that "The dobby logs and posts one notice for each run a successful catch-up lists as detached". It lists no test for the pass notice (`TestCatchUpRun_DetachedRunIsToldOncePerDetach`), and its `**Blast radius:** dobby` line predates this change to the pass. The review's observations already noted that the summary was stale; this fix widens the gap. If the fixer edits the summary, `lym loom validate-description` has to follow.

I found no other disagreement:
- The `catchUpRun` doc comment, the `catchUpNotice` field comment, the wiring in `wire.go` and the new `doc.go` bullet agree with the code.
- The marker is deliberately kept out of `runMarkerSuffixes`, because it lasts one detach rather than one batten run.
- My search of `contracts`, `docs/overview.md` and `internal/battenshed/doc.go` turned up no twin text about the detached catch-up that needed the same change.

Outside my lens: the pass marker and the dobby's in-memory `catchUpDetached` are independent, so one detach can produce two notices. For example, an owned-elsewhere pass posts, exits owned elsewhere, and the dobby's then-owed catch-up posts again. The new `doc.go` text does not claim otherwise.

Tool calls:
1. `grep` for "detached HEAD" and "catch-up" in `contracts`, `docs/overview.md`, `cli.go` and `battenshed/doc.go`, to find twin text the context had not shown.
2. `grep` for `tiergate.Require`, `runMarkerSuffixes`, the marker name and `Detached` in `handover.go`, to check the marker conventions and siblings; the context showed only parts of them.

No throwaway repositories created.
