```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency lens on the F1–F3 change set.

Finding sets left unchecked: none.
- **F1:** the preamble outcome of `area-trial-sandboxes-round-3.md` now agrees with its index entry (`docs/research/README.md:413`). The other reports and index entries in the search that mention these reruns already agree.
- **F2:** `0bcba8d75` and `ede59689a` appear only in the new report's preamble and Setup, so no other site needed the change.
- **F3:** "34 tenter starts" appears nowhere else under `docs`.

Findings:

1. **LOW**
   - **Changed text:** `docs/research/trial-step3-rer-c9a015-decisions.md:26`, the line "The run started under the installed `lym`, read then as built from `0bcba8d75` with a clean tree and holding tenter v0.13.1."
   - **Summary:** the line is over the 120-character limit, at about 124 characters after the list marker.
   - **Evidence:** the prose rule says to keep each line under 120 characters. Its exception covers only a single URL, code span or identifier that passes the limit by itself, which is not the case here.

Tool calls (no throwaway repository created):
- `grep` for the rerun and study slugs under `docs`: my context did not show which other files cross-reference them.
- `grep` for both build revisions and the start-count phrases under `docs`: my context did not show whether these appear elsewhere.
