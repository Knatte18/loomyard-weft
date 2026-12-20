```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the change set for F1–F3.

Findings whose set I left unchecked: none.

- F1: the search for the refusal and `FixedStrandName` found no other test that needed the same change.
- F2: the new design bullet agrees with the other summary bullets and with `walk.go`.
- F3: the review's set is the one ratchet test, and the summary now accounts for it.

**LOW**: `internal/orchroute/asker_integration_test.go` lines 1–2 (file header), made stale by the added assertion.
- **Summary:** the header says the file "proves Asker over a real hub" and describes only the walk. The file now also pins `FixedStrandName`'s refusal of a hub with no shortname record.
- **Evidence:** lines 100–105 call `FixedStrandName(h.Location)` after removing the record, and the header never mentions it. A reader looking for the test of that refusal would not pick this file from its header, and no other `orchroute` test covers it.

Tool calls:
1. `grep` for `no usable shortname record|FixedStrandName` over `internal`, `cmd` and `docs`: my context did not show the repository-wide set of references.
