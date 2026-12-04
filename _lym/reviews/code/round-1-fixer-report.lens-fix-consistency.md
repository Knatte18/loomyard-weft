```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 and F2 changes (`protocol.go` accept retry, `attach.go` socket derivation) for agreement with their surroundings.

No findings.

- **F2 flag and field:** `attachTarget.socket` and `--socket` now carry a file name, and the field comment and flag usage both say so. `becomeAttachClient` is the only reader of `target.socket`. The repo-wide grep for `--socket` found no other `attach-client` caller or doc that still passes a full path.
- **F2 imports and constants:** `tmuxDirPrefix` is still used in `internal/areacli/geometry.go` (lines 47 and 173), so no constant is left dead. The `lymtemp` import was removed from `attach.go` and the package vets clean.
- **F1 doc comments:** The `Serve` doc comment still matches the code. It says it returns the accept error otherwise, and non-transient errors still return it. The retry sentence was added. `acceptRetryDelay` and `isTransientAcceptError` have their own doc comments. The comment lint passes after the wrap fix in `aba00c151`.
- **F1 callers:** The `Serve` signature is unchanged, so every caller still holds.

Calls made:
1. `grep -rniE "accept error|accept a connection|--socket|attach-client.*socket|tmux socket"` over the Go and Markdown files in the repo: to find any sibling text or test that still treats `--socket` as a full path or still describes the old accept-error behaviour. My context lacked this.

No throwaway repositories were created.
