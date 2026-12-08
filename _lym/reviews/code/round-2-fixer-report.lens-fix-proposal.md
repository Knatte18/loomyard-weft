```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out as proposed (F11 and F12).

F11 (`StoreCompactionFor` and `RecordedTimes`): I found no case where the proposal goes wrong.
- I traced an unreadable stamp (found false), a stamp from before `Pruned` existed (zero `Pruned`, so idle gets the full gc), a live hub with an overdue prune (none, or geometric only when the repack is due) and a clock set back. Each gives the same outcome as the engine branching it replaces.
- An idle removal after a same-day geometric repack still gets the full gc. A failed run still writes no stamp.

F12 (`internal/reportengine/doc.go`, run-unit section):
- LOW: the added line "so a report covers only the runs whose tag is inside that window" overstates the limit. Housekeeping deletes an expired local tag only when origin holds it at the same commit, and only during a daily compaction. So a report can still include runs whose tags are past retention: tags origin lacks, or that no compaction has dropped yet. The run-unit section therefore says something the code does not do. Evidence: the code shows the reader takes every local tag, `records.TagRefs(fabriclayout.ArchiveTagPrefix)` at `internal/reportengine/source.go:77`. `fabriccore.DroppableArchiveTags` keeps an expired tag that origin lacks or holds at another commit. A wording that holds: "so a report may miss runs whose tag is older than that window."

Throwaway repositories created: none.

Tool calls:
- Read `internal/reportengine/source.go:65-95` to confirm which repository's local tags the report reads. My context did not have that file.
