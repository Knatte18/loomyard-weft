---
round: 1
entries:
  - key: show-reads-anchor-under-hub
    status: closed
    finding: F1
    reason: "2a4e0b4c8 makes describeSession in internal/areacli/show.go build the Location through lymcwd.NamedWorktreeThrough with a reader that always answers fs.ErrNotExist, which readRecordedAnchor treats as an absent marker, so show reads nothing under the hub."
---
