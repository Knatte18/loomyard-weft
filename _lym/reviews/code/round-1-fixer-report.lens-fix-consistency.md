```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F1–F3 change set.

1. **LOW**: `docs/research/farm-csharp-offline-proof.md`, "Other observations", the rewritten wall-times bullet.
   - The new first line, "The farm's wall time includes a restore of the projects and a build, while the local run found every project up to date for restore,", runs to about 130 characters after the list marker.
   - This breaks the repository prose's under-120 line rule. The surrounding lines of the file keep to it.
   - It can be split at the comma before "while".

I found no other disagreement in the changed text against the report's other sections, the `docs/research/README.md` index entry or `_lym/landing/summary.md`. The two `sent_dependencies` lists the parent read differ only by `Microsoft.TestPlatform.ObjectModel@17.12.0`, as the new paragraph says.

Tool calls: none.
