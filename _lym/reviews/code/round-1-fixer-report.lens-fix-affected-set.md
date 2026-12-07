```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1–F5 fixes.

Unchecked findings: none for F1, F2, F3 and F5. F4's search got no tool call of its own; the "run records live" grep already in context shows `internal/gatecli/doc.go` as the one site in that file, and the report help text already qualifies it ("inside a hub ... outside every hub").

1. **LOW**: F5's changed sentence in `internal/gatecli/doc.go` ("1 byte, or the hard limit when that is lower") has a twin that was left as it was.
   `internal/gaterun/doc.go:58` still says "the verb lowers its own soft core file size limit to 1 byte before it starts a shell", and lines 60-62 conclude that no process of the shell "leaves a core dump or wakes a crash handler".
   Under a hard limit of 0 the soft limit is 0 (`child_unix.go`, `limit.Cur = min(coreDumpAbortLimit, limit.Max)`), and the same doc says a limit of 0 does not stop the helper.
   The new `gatecli/doc.go` text also keeps "So no child ... leaves a core dump or wakes a crash handler" right after naming the lower-hard-limit case, where it does not hold.

No other findings. F1: the package's only tests that crash a child on purpose from the test process are in `exitcode_integration_test.go`, which the sequential test covers. F2: the only writers of `Rerun` are `tierrun.go:705` and `farmroute.go:742`, and both first-attempt writes share the rerun's key.

Outside scope: `redfirstcheckout.go:314` is a third `NewShellChild` caller with no row in the spawn test; the review did not ask for one.

Tool calls (no throwaway repository created):
- grep for crash signals and core rlimit in gatecli tests: context had only the `TestExitCodeOf` site.
- grep for `Rerun` writers and record writes across `internal` and `cmd`: context had gatecli only.
- grep for `NewShellChild`/`ShellFor`: context lacked the caller list.
- grep for core-limit and call-count prose across the repository: context lacked docs outside gatecli.
- read `internal/gaterun/doc.go:55-66`: the file was never read.
