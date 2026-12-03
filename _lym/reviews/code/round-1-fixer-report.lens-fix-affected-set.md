```yaml
lens: fix-affected-set
outcome: reported
```

Task: check the fix covers every member of each finding's site set (lens fix-affected-set).

**Unchecked findings:** F1 only. It is `decision`-class and the fixer did not change it. I reran the searches for F2 and F3.

**Findings**

1. **MEDIUM**: `internal/dobbyengine/doc.go` catch-up bullets, and the new `case run.OwnedElsewhere && run.Detached` in `CatchUp`. The beam dobby's hand-over, a consumer of the new `Detached` entries, drops them silently.
   - `internal/dobbyengine/handover.go:76` runs `if _, err := CatchUp(d.deps.CatchUp)`, which discards the report. It then ends the subject's processes, archives and exits.
   - Before the fix, a detached run owned elsewhere that failed to hand over made this path log `catch-up failing:` and kept the dobby up to retry.
   - It now succeeds with no log line and no notice, and the dobby exits with the pair still standing.
   - `doc.go` says "The dobby posts one notice for each run a successful catch-up lists as Detached", but `reportDetached` is called only from `daemon.catchUp` in `catchupwait.go`, never from `handOver`.
   - This path is where owned-elsewhere runs are the normal input, so the F2 case reaches it.

2. **LOW**: stale siblings of "a run owned elsewhere is handed over", which now excludes detached runs.
   - `internal/dobbyengine/handover.go:68-70` still says the catch-up "hands over each run another machine owns: its processes end, its local tips go under owner archive tags and its local pair is removed".
   - `doc.go`'s loop bullet "A beam dobby whose owner reads as another machine hands its runs over through the catch-up, archives the beam's local tips and exits" is unqualified too. Its catch-up section carries the exception.
   - `internal/hibernateengine/wake.go:100` ("the dobby's catch-up after the wake hands it over") and `internal/battenshed/innerrun_owner.go:114` state the same general rule. These two are marginal.

**F2 other sites:** the other `HandOverOwnedElsewhere` callers (`internal/beamcli/dobbydeps.go:334`, in the refused-parent settle, and `internal/loomcli/pusher.go:177,196`, which I saw only as search hits) are outside the catch-up. They do not feed the catch-up's error, so F2 does not need to cover them.

**F3:** covered. The non-test callers of `ReadDetachState` are `internal/loomcli/landingdeps.go:428`, whose consumers use `Dirty`, and the replaced catch-up call. No other catch-up read of detach state remains.

**Tool calls** (4; no throwaway repositories created):
- grep for hand-over callers and `CatchUpReport` consumers: the context had only partial hits.
- grep for prose describing catch-up hand-over and detach: sibling comments in other packages were not in context.
- grep for detach-state readers: needed to rerun F3's set after the change.
- grep around `dobbydeps.go:334`: that caller's enclosing function was not in context.
