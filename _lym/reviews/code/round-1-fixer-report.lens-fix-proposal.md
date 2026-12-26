```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals (F1, F2) that the fix carried out.

**MEDIUM**: `_lym/landing/summary.md`, "Tests" and "To check by hand" (made stale by F1 as proposed)
- The description now states two false things.
- It says "`TestNewDarn_Routing` now covers when the row runs, that it passes an unchanged branch, and that it halts a changed one." F1 removed the pass and halt assertions from that test.
- It says "No test runs the row against a real git branch". `historySubjectsStep`'s `DarnDepsBranchWork` in `internal/loomcli/historyfamily_pairhub_test.go` now runs the row over a real pair through `taskChangedPaths`.
- The review's F1 `fix` never mentions this file, although its Issue text quotes the second sentence.
- The description is the fixer's to edit under the change description rule. Run `lym loom validate-description` after editing it.

**LOW**: `_lym/landing/summary.md`, "What changes" (F2)
- The description says the profile `evaluation` sets `darn.no_change`.
- It says nothing about the profile now also emptying `darn.report_dir`, which changes behaviour on a hub that sets that key.

I built no case where either code change is wrong:
- **F1:** the wrong-base case is caught by the `parent-progress.txt` assertion. The cap raise to 224 matches the two added call sites.
- **F2:** an empty string in a profile block overrides as `reviewer_fan: ""` already does.

Calls made:
- One Bash call read `_lym/landing/summary.md` and grepped `docs` and `pattern` for the old cap. My context lacked the description's text. No doc found states the cap as a current rule.

I created no throwaway repositories.
