```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out as proposed (fix-proposal lens).

**1. MEDIUM: F2's "the dobby's tick starts it" does not hold for every pair that `SpawnDetachedPush` serves**
- **Changed text:** the new doc comment and Info log in `internal/fabricengine/spawn.go` ("the dobby's tick starts it" / "so the dobby's tick starts the pusher").
- **Also affected:** the same claim in the F5 log in `internal/runpusher/start.go`.
- **Evidence:** `restartHubPushers` (`internal/beamcli/dobbydeps.go:380-403`) covers only the prime, board and landing targets, plus `parentTargets`. `parentTargets` returns only pair targets "whose ledger entry holds landings, dropped ones or owed hand-overs".
- Other pairs get a start only through `DobbyRunsOf` (`internal/battencli/dobbyreads.go:465-466`), when `!inputs.OwnedElsewhere &amp;&amp; view.PairPresent`. That means a batten run this machine owns, driven by that dobby's worktree.
- **Case:** a tented session commits through fabric in a pair with no batten run, such as a hand-made pair or one worked in by `lym claude`. No pusher starts, and no tick ever starts one. The commit stays local until some unconfined process starts a push for that pair.
- Before F2, the in-tent pusher at least tried to push. F2's premise, "so the commit's push still happens", is false for these pairs.
- The skip itself can stand. The comment, the log and the summary's "pair targets" wording should be limited to the targets the dobby drives.

**2. LOW: F2 makes an in-tent anchor change record a push it never spawned**
- **Changed text:** the `tenting.Inside()` return of nil in `SpawnDetachedPush`.
- **Evidence:** `SpawnStatusPush` still returns `Spawned: true` (`internal/fabricengine/spawn.go`, `return fabriclayout.SpawnResult{Request: req, Spawned: true}, spawnDetachedPushFn(req)`). `AnchorChange.Finish` (`anchorchange.go:615-620`) then appends `KindPushSpawned ... "detached"` for both sides.
- The `FABRIC_SKIP_PUSH` path already behaves this way, but those variables are set deliberately, while the tent path happens in ordinary agent sessions.

No findings against the F1, F3, F4, F5 (apart from the log wording in 1) or F7 proposals. For F1, `lym gate farm pair` requires `gate.farm.ssh`, so the named `lym gate farm start` step is runnable on a paired hub.

Throwaway repositories: none.

Tool calls:
- grep of `internal/battencli/dobby*.go` for the pusher starts: my context lacked which pairs `DobbyRuns` hands to the starter.
- grep for `ensureFarmListener` in `internal/gatecli`: its body and the gate-call site were not in context.
- `sed` of `internal/gatecli/run.go` plus grep of `pair.go`: the listener-start condition was not in context.
- `sed` of `internal/gatecli/pair.go:196-222`: whether pair requires an SSH destination was not in context.
