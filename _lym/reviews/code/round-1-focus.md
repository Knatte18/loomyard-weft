---
round: 1
focus:
  - "internal/areaengine/file.go: does the new `window_placement` field default to `same` when absent, reject values outside off/same/next, and keep existing area files readable and rewritten without loss?"
  - "internal/areacli/placewindow.go: does the placement request take its mode from the area file instead of the desktop template, and is every failure path of reading that mode handled?"
  - "internal/areacli/hostexits.go, inside.go, doc.go: does the supervisor read the mode at start and hand it to the placement child consistently, with no caller left on the old source?"
  - "Scope against the board entry: it offers two routes (turn placement on, or state in D13's place that it stays off and say how the live check is run); does the diff land the chosen route fully, including docs/overview.md, without claims the code does not bear out?"
  - "Merge danger and the change description: the area file format gains a key another binary may read; check the door and blast radius it calls against that."
  - "internal/areaengine/file_test.go and hostexits_test.go: do changed assertions keep what their names state, and are the tests broad rather than per-case duplicates?"
---

Seed focus from the diff stat and the single commit in the range.
