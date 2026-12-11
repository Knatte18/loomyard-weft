```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F6 fixes and the envkit split against their sibling code, tests and docs.

Findings whose set I left unchecked: none.

no findings

Tool calls:
- Grep for text describing the window reopen across `cmd`, `internal`, `docs` and `contracts` (F1, F3, F6): the context held only some of those sites.
- Read of the window passages in `internal/battenshed/doc.go` and `internal/battenshed/template.yaml` (F1–F4 twins): the context held only grep hits for them.
- Grep for optional-subcommand and `detach-client` wording (F5): the context lacked the sites outside `probe.go`.

I created no throwaway repository.
