---
round: 2
focus:
  - "internal/boardengine/events.go, boardWriteDraft and its `case isMerge:` branch: settle whether a MergeTasks write that removed no entry, with a set_status on another entry, names the entry it actually changed rather than the upserted one."
  - "internal/boardengine/events.go, MergesInWriteText: settle whether a removed entry's slug holding a space is read back whole, and whether its earlier events still join the entry it was merged into."
  - "internal/reportengine/digest.go, ComputeDigest and the group closure: settle whether an event naming a handle the board no longer holds and no slug is shown under that gone handle, given the goal's rule that a handle is shown only for an entry still open on the board."
---

Each entry names a site the diff changed and the question to settle there.
