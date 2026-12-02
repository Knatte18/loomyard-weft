---
format: 5
approved: true
language: go
---

# Plan: Keep landed run records

A later study of landed tasks reads, per landed run, its decision record, review rounds, fixer reports, the parent's answers, the Describe text as merged and the drift verdict.
The records that live only under `.lym` today are kept in one tracked directory, `_lym/kept`, which the status commit stages and the archive tag carries: the parent-review ask record and its reports, and every landing fixer and fix review report.
Finalize also writes a landing record and one index row per landed run there.
`lym report landed` lists and extracts the kept records from the archive tags, and PATTERN states that archive tags are kept forever.

## Card Index

1 — kept-directory — name `_lym/kept`, stage it in the status commit, count it as run records and exclude its temp files
2 — landing-records — add the landing record and the index row, their writers and their sole parser, to shedrun
3 — kept-parent-asks — mirror the parent-review ask record and reports into the kept directory and seed a missing live record from it
4 — kept-landing-fixer-reports — copy every landing fixer turn's report and every fix review's report into the kept directory
5 — merge-returns-sha — return GitHub's merge commit SHA from the pull request merge
6 — find-landing — find a run's landing commit on the parent's first-parent history, squash fallback included
7 — finalize-index-row — keep the kept tip and landing commit at Finalize and write the index row before its records commit
8 — tree-entries — list a tree's entries with their kinds
9 — report-landed — add `lym report landed`, which lists archived runs and extracts one run's kept records
10 — pattern-retention — state the kept run records and the archive tag retention in PATTERN

## Shared Decisions

- D2 is dropped and D3 narrowed by the decision record's entry "Added after Discussion (parent, 2026-12-02)": PR-Review runs no agent since `pr-modes-no-agent`, so no PR findings subdirectory exists, and D3 covers the Code-Review and Drift asks.
- The kept directory is `_lym/kept`, named by `lymdirs.KeptDirName`, with the subdirectories `asks` and `landing-fixer` and the files `landing.json` and `index-row.json`. `shedrun` owns its accessors, and `burlerengine` joins the lymdirs names itself, as it already does for the live `.lym/parent-review` directory.
- Every kept file is written through `internal/state`, so its temp file is a `.tmp-*` sibling, which card 1's records-repository exclude line keeps out of every commit.
- A kept file reaches the archive tag through the run's next records commit: every transition's status commit stages the kept directory (card 1's `statusCommitPathspec` entry, pinned by `TestStatusCommitPathspec`), and Finalize's own commits through `commitRunStatus` stage it too (card 1, reached by card 7's tier1 rows). So a copy written in a row is committed by the transition that ends the row, before Worktree-Teardown archives the pair. No card changes teardown.
- A failed copy of a landing fixer or fix review report is logged and never changes a verdict. A failed write of the ask copies fails that ask update, since copy and record move together, and its error names the blocked path. A failed landing record or index row write fails the Finalize call as a failed stop whose error names `lym loom resume`, and every field comes from durable records, so the resumed landing writes the same.
- The plan tier0 budget: cards 1 (0.1 s), 2 (0.1 s), 3 (0.1 s), 4 (0.25 s), 5 (0.05 s), 7 (0.41 s) and 9 (0.3 s) add about 1.3 s, within the 60 s budget.

## PATTERN changes

- `PATTERN-run-records` — changes: Writing a run's friction note, usage or project record: only its one writer (`internal/friction`, shed's usage writer, `lym loom decision add` or `replace`); findings, ask answers, fixer and fix review reports, the landing record and the index row are tracked. (test) — [background](pattern/PATTERN-run-records.md)
- `PATTERN-pair-remote` — changes: Pushing run records, tearing down a pair or deleting an archive tag: the code branch follows the records side via the background pusher no transition waits for; remote steps hold the slug's teardown lock; teardown only via `internal/pairteardown`; archive tags are never deleted. (test) — [background](pattern/PATTERN-pair-remote.md)
