---
round: 1
focus:
  - "tools/forkaudit/forkaudit_integration_test.go, TestForkauditTraceCrossCheck: every case now shares one hub, records repository and report. For each row's wantReport and wantNotReport, can another row's fork satisfy or mask it, and does each check still tie to the fork it was written for?"
  - "Same test: compare the deleted per-row assertions against what remains, including the per-arm cross-checked totals that replace wantCrossChecked, the two narrowed Card pack disagreement checks, and the second --runs rb run that replaces the missing-records row. Is every rule the old rows checked still checked, and would a break in it fail the test?"
  - "TestForkauditReport: the steps now share one auditDirs and one transcript placement. Does each step still test what its name says given the state earlier steps leave (work directory contents, --out file, placed transcripts), and is the identical-second-run comparison against the earlier step's report still a check of replacing a report?"
  - "recordsRepo: does the fast-import stream build the same refs, parents, trees and blob contents as the former per-run git commands for local, origin and archive kinds, plan cards included, and does the exec.Command call follow the repository's rules for running git in tests?"
  - "_lym/landing/summary.md and the two commit messages: do their claims (before and after figures against the record's Measure section and Decisions, git calls per run, what every folded row still checks, only one file changed) match the diff and the recorded measurements?"
---
Seeded from the diff (one test file, two commits), the decision record and the landing summary. The entries name questions only and judge nothing.
