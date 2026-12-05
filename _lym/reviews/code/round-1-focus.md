---
round: 1
focus:
  - "internal/boardengine/render.go `parkText`: check against `Parks.Of` that a nested parked project, a member of a parked project, and an entry parked both by itself and by its project each show the right park; settle whether `parkedBy == t.Slug` and `bySlug[parkedBy]` hold in every case, including a parked project missing from `bySlug`."
  - "`parkText` returns empty for a done entry: settle whether that matches how `lym board list --text` and `Parks` treat done entries and a done project's members, as the goal says the README should match `list --text`."
  - "Every renderer of an open entry or project: settle whether any place besides the entry cells (`entryCell`) and `projectFacts` still hides the park, such as the root's facts line, the Independent or Draft tables, note tables, or the project row in the parent's table, and whether `**Parked**` markup reaches a cell without `cellText` escaping or breaks a table row."
  - "The goal asks for a project to be marked with that project's name; settle whether the 'Parked by' link text (`projectLink`) names the project and resolves to the right board file."
  - "Docs the repository's rules require beside a render change: settle whether the board spec or other docs that describe the README's columns and facts line need an update the diff omits, and whether the new `doc.go` paragraph is accurate."
  - "The move of the heading helpers to `renderbody.go`: settle that it is a pure move with no behavior change, that the new file follows the repository's file-header conventions, and that the lowered `render.go` ratchet entry equals the new line count."
  - "`TestRender_ParkMark`: settle test economy, whether the four subtests overlap existing render tests, and whether the `Parked` substring and prefix lookups can match the wrong line or pass vacuously."
  - "Commit message `Root-Cause:` trailer: settle whether it names the defect the diff removes."
---

The decision record holds only the board entry under `## Goal`, so the measuring stick is that entry.
