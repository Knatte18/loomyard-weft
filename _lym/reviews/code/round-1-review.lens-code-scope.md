```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decisions of the amended board entry (lens code-scope).

**Decisions.** The answer key is the decision record alone, with no `Added after Discussion` entries.

| Goal point | Built by |
|---|---|
| G1 Keep every report | C1. No index-listed report is deleted. The deleted `glyph-audit-2026-10-17/README.md` and `plan-writer-audit-2026-10-24/results.md` are folded into their `report.md`. |
| G2 Delete data and scripts of `acted-on`, `declined` and `superseded` studies | C1. The only non-`.md` files left under `docs/research` are the three `reed/typing-lag` test files. |
| G3 The same for `open` studies, unless the open question needs the files | C1. `reed/typing-lag` keeps its test because its fix is still unmeasured. I found no other open study whose open question needs a deleted file. |
| G4 Before a file goes, check that nothing needs it; allowlist entries go with their programs | C3 |
| G5 Make reports stand alone and name the commit | C2 |
| G6 Studies commit no raw data | C4, C5, C6 |
| G7 The rule goes into `darn-fragment-report.md` | C4 |
| G8 Raw data stays in scratch files | C4, C5 |

**Changes**

| Change | Traces to |
|---|---|
| C1 Bulk deletion under `docs/research` | G1, G2, G3 |
| C2 Report rewrites, including the merged glyph summary and plan-writer tables | G5; the merges also serve G1 |
| C3a Probe entries removed in `hermeticenv_test.go`, `linkcalls_enforcement_test.go` and `enforcement_test.go` | G4 |
| C3b `docsLinkIsResearchData`, its comments and its subtest removed in `docslink_test.go` | Forced by C1: no study `data/` directory is left for the exemption to cover |
| C4 No-raw-data rule in `darn-fragment-report.md` | G6, G7, G8 |
| C4b Operator-run program written under `.scratch/` instead of committed, same file | Forced by C4: the old text told the writer to commit a one-off program |
| C5 `retro-template-task.md` writes to `.scratch/retro`, and `retro_test.go` expects that | Forced by C4: the old text said to keep every file beside the report. The test edit is forced by the template. |
| C6 README: study shape, commit rule, where older data is, the kept test | G6, and forced by C1 |
| C6b README entries that linked deleted probes reworded | Forced by C1 |

**Findings: none.** Every change traces to a goal point or is forced by one, and every goal point has a change that builds it.

Three cases I judged and did not raise:
- **Open model benches.** `model-bench-opus-5-6.md:103` and `model-bench-sonnet-5-6.md:101` say the diffs' "tests can run later", and those diffs are deleted. Their preambles say only that nothing has acted on the study. Running the tests is an optional extra, and each report names `81f3798b9`, which holds the diffs.
- **Glyph audit without a commit.** `glyph-audit-2026-10-17/report.md` names no data commit. Its only deleted file was the README, whose content is now in the report, so it points at nothing deleted.
- **Dropped run instructions.** The sections removed from reports described how to run deleted scripts or listed deleted files. In the part of the removed lines I saw, no result table was lost. That listing was cut off within the `turns/` studies, so I did not check the rest of `turns/`, nor `twill/`, `weaver*` and `webster/`.

**Tool calls** (3; no throwaway repository created)
1. Removed lines of the changed reports that name no file: my context held mostly added lines. The output was cut off as noted above.
2. Each deleted folder's report status and whether it names the commit, plus the old `shrink-estimate` text and the opening of `adopt-build-revision`: the manifest had no such mapping.
3. Deleted files of four studies, and the outcome and follow-up lines of 14 open studies: needed to judge G3, and not in my context.
