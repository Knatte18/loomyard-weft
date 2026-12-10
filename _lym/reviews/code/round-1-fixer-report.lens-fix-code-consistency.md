```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 fix agrees with the files around it and covers every place the study's outcome appears (lens fix-code-consistency).

Unchecked list: none. F1's set is the report's preamble plus its index entry. I searched again for every reference to `llm-code-run-unconfined` in the repository's markdown. Only the preamble and `docs/research/README.md:338` turned up, and the fix changed both.

The two changed outcome texts say the same thing. Both open `open;`, which agrees with `status: open` as `researchOutcomeDisagreement` requires. They describe proposed changes 2 and 8 in the study's own words from `## Proposed changes` items 2 and 8. The gate run of `TestResearchPreamble` passed with these edits. I found no outcome text left stale elsewhere in the study's body.

no findings

Tool calls:
- One grep of the repository's markdown for references to the study, plus a grep of the study for stale status wording. My context did not include the repository-wide reference set or the study body below line 10.

No throwaway repositories created.
