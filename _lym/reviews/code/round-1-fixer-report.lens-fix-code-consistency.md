```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F4 change set against its siblings.

Findings whose set I left unchecked: none.

No findings.

Tool calls:
1. Grep for "creel inbox in|once" and "held by the hub" across the repository (`.go`, `.md`, `.yaml`), for F1 and F3. My context had only hits under `internal` and `docs`, from before the edits.
2. Grep for the unresolved-hub sentinels and read `internal/creelcli/hubdirectory.go:115-145`, for F2. My context did not show how that sibling translates `ErrUnresolved` or what the `creelfake` stand-in returns.
