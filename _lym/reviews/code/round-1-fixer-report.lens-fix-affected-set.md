```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

I reran the search for each finding whose premise is a set. The fix covers every member of all three.

- **F1:** `farm-dotnet-live-trial` appears only in its own report and in one `docs/research/README.md` entry (line 241). Both now carry the new outcome, and the entry still opens with `open;`. The remaining "nothing has yet acted" lines in the README (21, 259, 327) belong to other studies.
- **F2:** Every site that claims a `beam.gate_host` effect is already narrowed. That is the `asksForFarm` comment at `farmroute.go:162`, the doc line at `doc.go:521`, and the research outcome text. The other mentions describe the setting itself and make no claim about the printed line. The print sites at `run.go:614` and `run.go:635` are unchanged, and both use the same line form.
- **F4:** A grep for `farm counts only` and `tierCounterLeaf` across all `.go` and `.md` files finds nothing, so no leftover of the removed case remains.

Not checked: F3 and F5 have no set premise, so I ran no search for them.

I created no throwaway repositories.

Tool calls made:
1. One combined `grep` across the three sets, to rerun each finding's own search against the changed tree.
