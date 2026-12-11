---
round: 1
focus:
  - "internal/hubgeom/hubgeom.go sessionEnv: every strand launch and every EnvEntries caller now also loads the gate config. List those callers and settle what a gate config that fails to load or validate does to each, including the launch of a session needed to repair it, and whether a test covers that path."
  - "Reach of the setting: trace every way lym starts an agent session or a command on an agent's behalf (strand panes, relaunch and resume, standalone mode, subagents, closed area, gate calls run locally and on a farm) and settle whether docs/languages.md, docs/typescript-hub.md and the Geometry and PaneEnv comments state that reach correctly."
  - "The behaviour claimed for npm_config_yes=false: settle, for npx run without a TTY and with one, that it refuses a package the project does not hold and names it, that the spelling wins over what a session may inherit or a project .npmrc sets, and which other npm commands a session or a gate build runs read the same setting."
  - "Which row a hub gets: settle how gate.Language() picks the row, including machine overrides and a TypeScript project under another scoper, and whether the wording 'a hub of the row' and the research note's 'acted-on' outcome match the cases actually covered."
  - "Statements elsewhere about what a pane or EnvEntries exports: search comments, package docs, docs/ and config templates, outside the changed lines, for text saying it is the env config module alone."
---

Seed focus from the one commit in range (f58bdd8e9).
The decision record holds the Goal alone, so scope is measured against the board entry quoted there.
