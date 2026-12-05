---
verdict: APPROVED
---

The review range is `git diff 28130794a10ff0f8e85ee5fac05d2c5f38b8869f..HEAD`, one commit, `73a641a4f`.
The measuring stick is the board entry under the decision record's `## Goal`, which has no `Added after Discussion` entries.
Both goal points are built:

- An entry's own park shows on its row with the reason, through `parkText` in `boardView.entryCell`.
- An entry parked by its project shows `**Parked** by` with a link whose text is the project's handle and title.

A project has no row of its own, so its facts line carries the same text.
`lym gate test ./internal/boardengine` passed at tier0 on this tree: 1042 passed, 0 failed.

Each focus entry, settled:

- `parkText` against `Parks.Of`.
  A nested parked project, a member of a parked project, an entry parked both by itself and by its project, and a project chain that loops all resolve correctly.
  `Of` returns the entry's own park first, which matches the `list --text` column in `internal/boardcli/text.go`.
  `Parks` and `bySlug` are both built from the same `ordered` slice in `newBoardView`,
  and `RenderOrder` drops no entry, so `bySlug[parkedBy]` always holds the project.
- Done entries.
  `parkText` shows nothing for a done entry, while `list --text` prints the park on every row.
  This is not a defect; see `## Rejected`.
- Every renderer of an open entry.
  Every call site of the old `entryCell` now calls `b.entryCell`: the Running, Ready, layer, note and Done tables.
  Both callers of `projectFacts`, the README section and the project file's header, show the park.
  An open project has no row in its parent's table, only a section with a facts line.
  The root's facts line returns before `parkText` runs, and the root carries no park.
  The reason goes through `cellText`, and `projectLink` escapes the handle and title, so a pipe cannot break a row.
- `projectLink` names the project by handle and title and links `project-<slug>.md`.
  `renderFiles` writes a file for every project in `ordered`, done ones included, so the link resolves.
- Docs.
  The new `doc.go` paragraph is accurate and documents only this package.
  No other doc describes the README's entry cell or facts line, so none goes stale.
- The move to `renderbody.go` is a pure move: the moved text matches the removed text byte for byte.
  The new file has a file-level comment that says what it holds.
  `render.go` has 1110 lines, which equals its lowered ratchet entry, and `renderbody.go` is under the cap.
- `TestRender_ParkMark` covers a behaviour no other test covers, in one table test.
  Each lookup fails when its line is missing, so no row passes vacuously.
  The `UnparkedShowsNone` row checks a line that exists for the absence of `Parked`.
- The `Root-Cause:` trailer names the defect the diff removes: the renderer never read the park.

The change description's claims hold against the diff.
Its `two-way` door also holds: the diff changes only rendered markdown that people read.
No other binary reads that markdown, no config meaning changes, and nothing is deleted or pushed.

## Rejected

- The README hides the park of a done entry while `list --text` shows it.
  A park holds only a release, so it says nothing about a done entry.
  The goal's complaint concerns open draft and released tasks.
  A done entry renders in its own Done section, where a park would be noise.
  `doc.go` states the README behaviour ("An open entry under a park").
- The test pins rendered README wording, which only a person reads.
  The rubric's test-economy list flags assertions on static prose, not text rendered from board data.
  This package already pins rendered marks the same way in `TestRender_AheadOfMark`.
