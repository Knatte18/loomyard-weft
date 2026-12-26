```yaml
lens: fix-code-consistency
outcome: reported
```

Task: the fix-code-consistency check of the change set (`docs/dotnet-hub.md` and the three research files).

Findings whose set I left unchecked: none.

No findings.
- **F1 and F2:** the new sentences agree with `## Tiers` in the guide (line 58), `docs/gate-farm.md:1000-1008` and the `gate_host` comment at `internal/dobbyengine/template.yaml:15`, as far as the search output shows that comment. The search found no Finalize-gate sentence of the same kind in the TypeScript or Python hub guides.
- **F3, F4 and F5:** the search found no CA1502, `CodeMetricsConfig` or `Directory.Build.props` mention outside the changed section, apart from the excluded research and record directories. "Three edits" still holds.
- **F6:** the slug is at both places the finding names, in each report and in its index entry, and the first word of each index outcome is unchanged.

Tool calls:
- grep for `gate_host` and Finalize-gate statements: the sibling docs were not in my context.
- grep for CA1502, `CodeMetricsConfig` and `Directory.Build.props`: needed to find twins of F3 to F5 elsewhere in the tree.
- Read of `docs/gate-farm.md:985-1024`: I needed the full text of the fallback rules that the first grep hit.
