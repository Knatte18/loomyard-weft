```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the F1–F3 fixes cover every site making each claim.

**Findings left unchecked:** none.

**Result:** no findings.

- **F1** (17.12.0 as the missing package, and proof of `83c515604`): the report heading and new before-record paragraph, and the summary's opening sentence, are changed. The remaining mentions, including the `docs/research/README.md` index entry, say 17.12.0 was sent and the restore passed, not that it was shown to be the missing package. The message of the earlier commit `1b3caa9c2` still says "which the restore used to miss". It is commit history outside this change set, so I don't count it as a finding.
- **F2** (no fallback feed): the report's `NU1900` sentence is the only site found, and it is changed.
- **F3** (local run skipped a build): both sites, the report's wall-time bullet and the summary's **Wall times** bullet, are changed. The search found no other.

Tool calls:
1. `grep` for the F1 claim terms in the report, summary and index, plus `git log main..HEAD`: my context lacked a search across these sites and the original commit message.
2. `grep` for the F2 feed and `NU1900` wording in the same files: my context had no search showing there was no second site.
3. `grep` for the F3 skip and wall-time wording, plus `git diff HEAD~1 -- docs/research`: my context lacked the committed diff and a search for twin sites.

I created no throwaway repositories.
