```yaml
lens: fix-affected-set
outcome: reported
```

No findings. Set-premise findings covered: F1, F3, F4 and F2 each have one search, and none turned up a missed member.

- **F1:** no reference to `glossaryTerms` or `TestCoreGlossaryTermsAreInTheFullGlossary` remains outside `_lym` and `.lym` records.
- **F3:** the only glossary-verb exception is `cli.go:77`, and the only other leaf-name check there is `cmd.Name() == groupName`. That one is untouched by the finding and the group name is `heddle` only.
- **F4:** "unattended mode" and "overnight mode" appear only in `glossary-core.md:26`, now scoped to `full`, and `glossary.md:41`, the full-autonomy line. No other file carries them.
- **F2:** every file that names the core or the full glossary agrees with the new rule: `doc.go:5-7`, `pattern/PATTERN-heddle-instructions.md:13-14` and `shipped.go:37,43`. The first two describe the files by role only, so none states a rule that conflicts with "a change to a term changes its core line".

I left unchecked the Discussion stencil's marker note. The review says it adds settled terms to the full glossary only. My grep covered `_bolt/_lym/stencils` for the filenames and found no stencil hit, so I did not read the stencil's own text.

Tool calls (2):
1. A combined grep for the F1, F3 and F4 sets. My context lacked any repo-wide search for them.
2. A grep for `glossary.md` and `glossary-core` references across the repo and stencils, for the F2 set. My context lacked the full reference list.

No throwaway repositories created.
