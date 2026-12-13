---
round: 1
focus:
  - >-
    D3 selection and dating, in ExpireOriginArchiveTags, dateOriginArchiveTags and originRecordsBranchStems of internal/fabricengine/housekeeping.go and OriginArchiveTagsToExpire of internal/fabriccore/housekeeping.go:
    do the listing order, the records-branch match under any prefix, both hub layouts and the per-tag failure isolation match D3,
    and what happens to the single by-SHA fetch and to the other git calls when origin holds very many tags the store lacks.
  - >-
    D4 push round, in pushManyInRound and runPushRound of internal/gitrepo/pushround.go and DeleteRemoteTagsLeased in internal/gitrepo/tagdelete.go:
    are existing single-push callers unchanged, is every queued request answered once across split pushes and round failures,
    is each ref's outcome classified from its own result, and does the per-push ref cap keep one command line within the bound D4 names.
  - >-
    D5 local drop, in dropExpiredArchiveTags, archiveCopyKeeps and teardownLockHeld:
    is every keep condition of D5 applied, including an unread origin, a store with no origin remote and an unreadable pending-teardown set,
    and can a teardown running concurrently on this machine lose a tag between the reads and the update-ref.
  - >-
    D5 existing-hub check, in originDiscardedArchiveTags and countCommitsOriginLacks of internal/fabricengine/clone.go:
    do the discarded names match the form of the tag tips they are filtered from on both hub layouts,
    is the retention read from the right config layers there, and does an unreadable input keep the tags counting as work.
  - >-
    D2 daily job, in internal/dobbyengine/archivetagexpiry.go, internal/dobbyengine/loop.go and hubArchiveTagExpiry in internal/beamcli/dobbyprime.go:
    for each path (retention off or unreadable, another owner, pause before or between batches, shutdown, failed listing, failed fetch, error after listing)
    do the day-ending, retry, counts, log line and event match D2.
  - >-
    D4 guard, in cmd/lym/destructiveguard_test.go: does the new token scan hold for every file the acceptance criteria name without loosening any check that held before.
  - >-
    Tests against the acceptance criteria for D1 to D5, chiefly internal/fabricengine/broadarchiveexpiry_test.go, internal/gitrepo/tagdelete_integration_test.go and internal/dobbyengine/archivetagexpiry_test.go:
    is each named case really exercised, and did the two later fix commits weaken what any test checks.
  - >-
    Documentation the record names: pattern/PATTERN-pair-remote.md, pattern/PATTERN-fabric-boundary.md, PATTERN.md, internal/fabricengine/template.yaml, internal/reportengine/doc.go and the package docs.
    Do they agree with each other and with the code, and is any other comment or doc that says origin keeps archive tags for good left stale.
---

Seeded from the decision record, the commit list and a read of the main production hunks. No finding has been judged.
