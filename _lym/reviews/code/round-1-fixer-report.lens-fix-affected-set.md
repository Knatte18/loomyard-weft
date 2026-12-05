```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- F1: the owner-elsewhere row is the only owner case the exit relaunch needs. The existing owner tests already cover the live-strand paths.
- F2: `strandNotLive` is the only caller of `restart.Exited`, and `restart.go:123` is the only relaunch log line. Both exit paths are therefore covered.
- F3: `prompt_test.go` was the only test asserting the exit-relaunch stencil's `lym area stop` text. The other `lym area stop` assertions in `internal/areaengine` and `internal/areacli` test different behaviour.

Tool calls (1):
- Ran one `grep` for `lym area stop` in test files and for `restart.Exited` and the relaunch log line in `.go` files. My context lacked a repo-wide view of other asserters and callers.

No throwaway repositories were created.
