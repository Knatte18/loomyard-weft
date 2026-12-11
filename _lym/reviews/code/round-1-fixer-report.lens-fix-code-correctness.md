```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (the probe guard in `tenting.go` and the deep-path rows in `probe_test.go`).

1. **LOW** — `internal/tenting/tenting.go`, `Check` doc (the sentence "A start tenter refuses, or whose shell cannot run, is an error that matches ErrRefused and holds tenter's output.")
   - **Summary:** the F1 guard gives `Check` a new failure that its doc does not state.
   - **Evidence:** with guarded paths and no runnable `find` or `id`, the shell starts and the script then does `exit 1`. `checkOf` turns that into `ErrRefused`, which is neither a tenter refusal nor a shell that cannot run. The temporary test showed `refused=true ... the start's shell exited 1: tenter probe: find or id cannot run`. Only the unexported `probeScript` doc got the new sentence.

No other findings. I traced these cases:
- **No guarded paths:** the `[ $# -eq 0 ]` test comes after `shift`, so the `codeRunConfinement` and `revivalLine` checks skip the guard.
- **Missing `find` (127), denied exec (126) or empty uid (1):** each reaches the brace group and ends the script, and `checkStart` turns that into a refusal.
- **Healthy host:** `find / -prune -user "$uid"` exits 0 whether or not `/` belongs to that user, and its output is discarded.
- **Tests:** the red checks in the transcript show the `e` row dropping out when the `opens` route is broken, and the `d` row when the `writes` route is broken.

Further tool calls: none.
