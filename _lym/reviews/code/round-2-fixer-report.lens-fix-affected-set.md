```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of F13 and F14 (the file-length set).

no findings

Unchecked findings: none. F12 is `decision`-class and was not fixed.

Every non-test Go file under `internal/` and `cmd/` that changed since `3c4a5e53e0bd` is within its limit:
- `run.go` is at 999, under the 1000 cap.
- `tierrun.go` is at 1064, equal to its ratchet entry.
- All the others are under 1000, including `farmroute.go` at 774 and `doc.go` at 974, and none has a ratchet entry.

Tool calls:
- One `git diff --name-only` with `wc -l` and ratchet lookup per file: my context lacked the line counts of the branch's other changed files.

No throwaway repositories created.
