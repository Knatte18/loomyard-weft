```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the F1/F2 change set in commit `4d1e6743c` for agreement with the sibling docs.

Findings whose set I left unchecked: none.

1. **LOW**: `internal/tenting/writeprobe.go:19`, the `probeScript` doc, the unchanged twin of the F2 sentence.
   - **Summary:** it still gives the per-entry cost as one open, while the reworded `Confinement.Check` doc now says one open and two mode changes.
   - **Evidence:** `writeprobe.go:19` reads "Each entry costs one open in that shell and no new process." `tenting.go:725` reads "A read-only loose object there costs one open and two mode changes within a batch's chmod runs."
   - **Weighing:** `writeprobe.go:18` states the batch's two `chmod` runs "whatever its count of entries", so a reader can take the mode changes as costing nothing per entry. That is the understatement F2 named.

Everything else agrees:
- **F1:** the two doc comments carry the same wording, and `_lym/landing/summary.md:31` already says a check killed mid-batch can leave owner bits on that batch. The search found no other statement of the loss.
- **F2:** apart from the line above, the search of `internal/tenting`, `docs` and the summary found no other statement of the per-entry cost.

Tool calls:
- `grep` for owner-bit and mode-restore wording across Go, Markdown, YAML and the landing summary: my context held no repo-wide search of the current text for F1.
- `grep` for per-object cost wording in `internal/tenting`, `docs` and the landing summary: my context held no search for F2.

I created no throwaway repository.
