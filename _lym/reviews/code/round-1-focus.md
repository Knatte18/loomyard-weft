---
round: 1
focus:
  - "Trace every path by which the README and each project file (root and done projects included) reach a done entry or a done project: entrySections, childProjects, projectBody, the project file headers and up links, and the settings and mode lines in internal/boardengine. Settle whether each matches the goal's 'no Done section, no done entry, no row anywhere, open project under a done one stays under the root'."
  - "In internal/boardengine/view.go and doc.go the change keeps a Done section in board-data.js and board.html. Settle whether that agrees with the goal's wording on which rendered files change and which commands keep showing done entries."
  - "Read the edited and neighbouring comments on BoardView, viewProjects, sectionOf and childProjects against what the code now does, in particular where the viewer and the README place an open entry or project under a done project."
  - "Search docs, plugin skills, command help and Go comments for text that still describes or pins a Done section or done rows in the markdown board files, including wording that does not use the word 'section'."
  - "In internal/boardengine/view_test.go, check MarkdownBoardFilesListNoDoneEntry against viewFixture: whether each needle would have matched the old render, and whether the done-project cases the goal names are all pinned."
---
The seed focus comes from the decision record's goal and the single commit in the reviewed range.
