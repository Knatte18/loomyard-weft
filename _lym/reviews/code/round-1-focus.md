---
round: 1
focus:
  - "internal/hubview board write handler: does the revision check run under the board's write lock, and does a stale-revision write answer 409 with the fresh entry beside the operator's edit, for every write kind (including queue move, park, unpark, priority via the upsert under checkParkChanges)?"
  - "internal/boardserve removal: are the write handling and checks moved into hubview rather than rewritten, and does any caller, doc, registration check or config still reference boardserve, `lym board serve` or board.html's served mode? Does runproc still recognise RoleBoardServer?"
  - "lym board open (boardcli, viewcli, internal/hubboard): does it open the hub view's Board layout, and is the hubboard wiring shared without an import cycle or duplicated logic?"
  - "internal/reportengine daily aggregate (costdays.go, costruns.go, cost.go): does cost by day and model count unknown-cost sessions apart, and do the cost panels (C1, C2, C3, C5, C6) read only through reportengine? Check SVG charts for a title on each mark and CSP-safe attributes (no style attributes)."
  - "PATTERN.md and pattern/PATTERN-hub-view.md: does the landed PATTERN-hub-view entry match the record's text, do the five shortened entries match their recorded decisions, and does the tier0 scan find no http.Server, http.Serve or http.ListenAndServe outside internal/hubview?"
  - "File length and test economy: production Go files under 1000 lines (PATTERN-file-length ratchet), tests at the lowest fitting tier, no redundant tests, hub fixtures via hubforge; check the new formkit and the moved owneronly_windows_test.go."
  - "Docs per D18: docs/hub-view.md, docs/design/gui/spec.md, docs/overview.md, and the research study's preamble and index entry; do they say what the code does, and do comments and commit messages follow the repository's conventions?"
---

Round 1 seed from the decision record and the plan's diff stat. Entries name where to look and what to settle, with no verdicts.
