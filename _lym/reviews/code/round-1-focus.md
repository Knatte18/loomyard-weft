---
round: 1
focus:
  - "internal/dobbyengine/tasksetting_test.go: do the rewritten tests still check what their names and doc comments state after switching from LookupWindowPlacement to LookupWithSource, and was any assertion widened or dropped?"
  - "internal/dobbyengine/doc.go: does the package doc read correctly after the function is dropped from its list, with no remaining reference to LookupWindowPlacement anywhere in the repository (docs, specs, comments)?"
  - "Delete group: confirm no caller of LookupWindowPlacement remains outside _lym, .lym and .scratch, including non-Go files."
---

The diff is small and removes one function that only tests called.
The decision record's idea allows removal or a first production caller; the diff takes removal, so check that choice leaves no dangling reference.
