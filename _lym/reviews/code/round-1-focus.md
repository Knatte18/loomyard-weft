---
round: 1
focus:
  - "Deletion safety (1c0c63da3): for the deleted files, does any code, test, tool, stencil, manual, Go comment or surviving document still read or name one, including plain-text and code-span mentions the markdown link scan does not see? Check the `docs/research/retro` readers in `internal/retroengine` too."
  - "Deletion selection: was anything deleted that is a report, or the only place a study records its outcome (several deleted files are `.md`), and for each study reading `open`, was anything deleted that its open question needs? Is every file kept beyond a report justified by that rule?"
  - "Completeness: does any study still hold raw data, extracted tables or one-off scripts under `docs/research`, in any format including ones embedded or saved as `.md`, that the decision record says should go?"
  - "Rewritten reports: does each report that depended on a deleted file now stand alone, and are reports that were left untouched also free of such dependence? Spot-check added figures and method descriptions against the data at `81f3798b9` (`git show 81f3798b9:<path>`), and check that the named commit holds each file the text refers to."
  - "README index and preamble (docs/research/README.md): do the new sentences and the reworded entries agree with the tree as it now is, including what they say about older data and about which studies keep a test?"
  - "Keep-from-growing rule (5e3a4cc8e): do the darn report fragment and the retro task template agree with each other and with their consumers (`tools/retro`, `tools/tokencount`, `internal/retroengine`, manuals), including whether the scratch output paths work as written and whether any other shipped writer text still tells a study to commit data or scripts?"
  - "The operator-run program case in darn-fragment-report.md: with the program now under `.scratch/`, can the operator find and run it as the passage says, and does the report still name what was measured and how?"
  - "Loosened checks: does the removal of the research-data exemption and its subtest in `internal/lymcwd/docslink_test.go`, and of the probe allowlist entries in the three enforcement tests, match what the tree now holds, and is the `Loosened-Check:` line's claim accurate?"
---

Seed focus only; no verdict on the diff is implied. The answer key is the decision record at
`_lym/discussion/decision-record.md`, and the diff has two commits: the stencil rule and the bulk deletion with report rewrites.
