---
round: 2
focus:
  - "`OriginOnlyBranches` in internal/fabriccore/cleanup.go and `readOriginOnly` in internal/fabricengine/cleanuporiginonly.go: for each branch prefix a machine may have (empty, one ending in `/`, one without `/`, and one differing from the prefix that made the branch), can a branch of a run another machine owns, or of a run that still stands, be listed or deleted?"
  - "`originRunLedger` and `readOriginOnly` in internal/fabricengine/cleanuporiginonly.go: does every way of failing to read the runs or their owners (absent ledger file, unreadable board tip, failed owner lookup) keep every origin-only branch and report a reason, and does a test in internal/fabriccli/cleanupremove_integration_test.go or internal/fabriccore/cleanup_test.go fail if that guard is removed?"
  - "Parent and owner resolution in `readOriginOnly`, and the re-read under the teardown lock in internal/fabricengine/cleanup.go: can a board entry the local board lacks, or a claim another machine makes after the listing, lead to a delete of a branch a run needs?"
  - "Review pairs: compare what an origin-only `cleanup --apply --remote` does to a reviewed author's branch with the review-pair section of pattern/PATTERN-pair-remote.md, which says no verb archives or deletes a branch on origin for such a pair."
  - "Reporting of origin-only branches against the task's goal: which such branches are left out of the envelope with no entry or reason, and does any skipped entry also stay out of what `--apply` sweeps (`cleanupRun.candidates` in internal/fabricengine/cleanup.go)?"
  - "Claims against behaviour when the delete is handed to the detached child: `archive_tag`, `remote_pending` and `remote_kept_reason` in internal/fabriccore/cleanup.go and internal/fabriclayout/verbresults.go, _lym/landing/summary.md, the cleanup help and `--remote` flag text in internal/fabriccli/fabric.go, internal/fabriccli/doc.go and pattern/PATTERN-fabric-boundary.md."
---

The entries follow the areas where the fixes are expected to change behaviour or wording.
