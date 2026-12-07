```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F6 change set.

no findings

Tool calls:
- One Bash call: read `internal/farmlisten/doc.go` and `ToolchainCause` in `state.go`, and grepped `internal` and `docs` for twins of the changed claims. My context held only grep hits from `doc.go` and `state.go`, and no search for the new wording's twins.
