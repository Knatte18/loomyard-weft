---
round: 1
entries:
  - key: empty-subsection-filter-merge-bypass
    status: closed
    finding: F1
    reason: "cd646eca2 changes programKey's guard in internal/gitexec/confine.go:253 from at <= 0 to at < 0, so filter..clean and merge..driver reach the filter and merge cases, and TestRepositoryOverrides adds AnEmptyNamedFilterOrMergeDriverIsOverridden wanting -c filter..clean= and -c merge..driver=<neutral merge-file driver>"
---
