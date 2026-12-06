---
round: 1
focus:
  - "internal/heddleengine/overview.go `overviewPlaces`: check the grouping by reached table rows against the Goal. Does each entry show in one row and one section naming every file it reaches? Does a group sorted by `slices.Compare` of its rows keep a stable, sensible table order, including a group whose rows begin another's?"
  - "internal/heddleengine/overview.go `overviewPlace.object` and `objectPlaceText`: both read `targets[0]`. Can one entry set reach a JSON-object target together with a text or prompt target, so that a group mixes kinds? If it can, does the section and summary come out wrong?"
  - "internal/heddleengine/overview.go `placeTitle`, `joinedList` and `placeReach`: look for failure paths and wording. Cover an empty list, a mixed file-and-prompt group, several prompt sessions, and a duplicate or distinct delivery line per file. Is the title and reach text correct for each?"
  - "Scope against the Goal: what renders into each worktree file must not change. Does the diff touch only the overview rendering, with no change to the render path of `CLAUDE.local.md`, `AGENTS.override.md` or the other worktree files? Does the `doc.go` addition stay accurate?"
  - "internal/heddleengine/overview_test.go `TestRenderOverview`: do the new assertions check the once-only rule and the combined row and section title from literals, rather than from the code under test? Judge test economy; flag no per-case duplicates."
---

Seed focus for round 1. The diff is one commit across `internal/heddleengine/{doc,overview,overview_test}.go`.
The answer key is the decision record's `## Goal` entry alone.
