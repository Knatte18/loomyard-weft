```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check, from a correctness view, the code this fix changed. The fix changed one line of the doc comment on `agentActivityFor` at `internal/loomcli/looparm.go:223`.

no findings

- The commit changes no function, branch, signature or test. It only rewrites that doc comment, so I had nothing to run step by step, no caller to re-check and no new test to break.
- The new text, "a held drift capture marker, capture lock or compare marker", matches `driftengine.Active` at `internal/driftengine/spawn.go:447-455`. That function probes `p.CaptureMarker`, `p.CaptureLock` and `p.CompareMarker` in that order and reads a held one as activity.
- The comment's later sentence, "a drift lock a dead process left reads free", still holds for the marker. `Active` probes it the same way as the other two, through `ProbeLock`, which is flock-based, so a lock left by a dead process reads free.
- `go build ./internal/loomcli` passed, and the gate for `./internal/loomcli` passed: 1945 passed, 0 failed.

I created no throwaway repository and made no further tool calls.
