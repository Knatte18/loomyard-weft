---
round: 3
focus:
  - "D4's start bullet in _lym/discussion/decision-record.md copies the hub directory's friction notes into a fresh attempt directory under the dobby's .lym, keeping the runs/<slug>/ layout. Settle whether that copy now names its writer as the same internal/friction copy function D2 uses (temp name, then rename into place), and whether the Constraints bullet for PATTERN-run-records names that function as the writer of both the hub directory's copies and the attempt-directory copies."
  - "internal/friction is a leaf package with a closed import set (pattern/PATTERN-leaf-packages.md, internal/friction/leaf_enforcement_test.go). Settle whether D2, D4 or the Constraints keep the hub friction lock and its polling wait in the callers (battenshed's Land and the dobby step), so the copy function needs no import outside that set."
---

Both entries cover the one design fix still open: who writes the attempt-directory copies, and where the lock wait lives once both copies go through one `internal/friction` function.
