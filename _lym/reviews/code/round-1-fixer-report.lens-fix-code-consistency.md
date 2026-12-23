```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F6 fix change set.

Sets left unchecked: none. F5 was searched across the whole repository and the old subtest name is gone. F4: a search of the diff found no added comment line that names another package's symbol.

Findings:
- **LOW**, `internal/hubregistry/doc.go` (F6 lines): "or the directory's name when there is none" leaves out that the `-LYMHUB` suffix is stripped. `HubName` returns `strings.TrimSuffix(filepath.Base(hubPath), fabriclayout.HubSuffix)` (`internal/hubregistry/repository.go:62`), and its doc says "without the suffix every hub directory has". The new line in `internal/machinecli/doc.go` ("or of its directory when it has none") is loose in the same way.

The `desktoplauncher` package doc, `docs/overview.md:1180` and the `Add` callers agree with the F1 and F2 changes.

Tool calls:
- Diff of added comment lines since `dd1c692`: the whole change's diff was not in context.
- Repository-wide search for the old subtest name: the parent searched only `internal` and `cmd` in its second search.
- Search of docs and code for launcher naming: twins outside the files already read.
- `desktoplauncher/doc.go` and the `docs/overview.md` paragraph: neither had been read.

No throwaway repository was created.
