```yaml
lens: fix-affected-set
outcome: reported
```

**Findings: none.**

Searches rerun, one per set-premised finding:
- **F6** (the "scope diff or all" way-forward wording): no other occurrence remains. `only.go:95` says "set the key's scope to diff or all" for a scope-marked key. That is a different refusal and does not take `--copies`.
- **F7** (writer keys in docs): `docs/dotnet-hub.md` and `gateslot/template.yaml` agree on `own`. The `docs/research` hits are dated records of past runs, so they stay as they are.
- **F8** (derive error wording): the remaining "impacted set" error is at `scope.go:564`, in `tier0BaseScope`. That function calls `DeriveTargets` directly and never derives for `own`, so the wording still holds there.
- **F9** (`Targets` doc): only the type doc named the impacted set; the `DeriveTargets` and `DeriveChangedTargets` docs already match.
- **F2, F3, F4, F5** are single-site findings, with no set to rerun.

Tool calls:
1. grep for "diff or all" in Go and Markdown, to check F6 for other sites.
2. grep for darn-write/code-burler-fix scope lines, to check F7 for other docs or configs.
3. grep for DeriveTargets and the error text, to check F8 and F9.
4. Read `scope.go:540-566` plus a grep of the error text, to confirm the second site is out of F8's reach. My context lacked that code.
