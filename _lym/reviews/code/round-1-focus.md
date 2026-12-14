---
round: 1
focus:
  - "internal/boardengine/recur.go recurDue and recurringTaskFields: walk every state and mark a note can carry (done status, park, outsider_text, filed_by, priority, issues, depends_on, isolated, any other per-entry setting) and settle for each whether the filing and the filed task treat it correctly, including what a released task copied from the note loses."
  - "Who may set recur, and what that lets happen unattended: settle whether a session that may not release or start a task can get one released and run through a recurring note, comparing the gates on upsert parked, status and release with the absence of one on recur."
  - "Every write path that can change a recurring note's kind, slug or existence (promote, rename, merge, done, remove, note folding at landing, replay): settle whether checkRecur refuses, drops or lets through recur and recur_filed on each, and whether a refusal there blocks an operation that worked before."
  - "fileRecurringTask and boardCriticalSection: settle once-per-period across a restart, two machines and a replay conflict on recur_filed or on the filed task's slug, a slug the board no longer holds or holds as another entry, and whether noWrite, releasedFiling, the why and the release behave as the raddle filing's do."
  - "internal/dobbyengine/loop.go and recur.go with internal/beamcli/dobbydeps.go: settle under which holds, pauses and early tick errors the filing runs or is skipped, what a persistent refusal or board-open failure does, and whether the package docs' and docs/overview.md's claims about this match the code."
  - "The two recur_test.go files: settle which claimed behaviours (replay merge, park, taken slug, refusals, joined errors, prime-only wiring, triage exclusion, recur_filed refused in a payload) have a test that would fail if the behaviour broke, and whether any test is redundant."
  - "internal/boardcli/cli.go upsert Long versus internal/boardcli/doc.go: settle whether the lines removed or compressed to fit the byte cap drop anything a user of the help needs."
  - "Consumers of notes outside the diff's edits (triage, board-tidy stencil, renderers, list and get output, other agents that close or remove notes): settle whether any call site still treats a recurring note as ordinary finishable work."
---

Seed focus for round 1, taken from the committed diff and the decision record.
The record holds only a goal and no rulings, so scope is measured against that goal: a hub can define a recurring task the dobby files once each period, and none is filed with it by this task.
