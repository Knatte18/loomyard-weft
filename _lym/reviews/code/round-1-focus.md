---
round: 1
focus:
  - "Behaviour outside an area: in the packages that lost inside-an-area or over-an-area-hub branches (cmd/lym/main.go, reedcli, reedengine, creelcli, creelengine, slackcli, slackengine, hubgeom, hubregistry, proc, githubclient, claudeengine, codexengine), does each surviving path do what a process outside any area did at the base commit?"
  - "Tent behaviour: does shuttle.tenting and lym tenter work unchanged, given edits to tentcredentials.go, tentaccount.go, reedcli/tented.go, tenter.go, hubgeom/hubdaemontent.go and githubclient's credential directory?"
  - "Moved helpers: does every helper still needed outside the area (for example internal/beneath and whatever replaced areaengine.HostProc and EngineConfigDir) keep its behaviour, its tests, its platform variants and its guarantees, under a name and package that fit?"
  - "Leftovers by concept, not only by name: do any code paths, flags, fields, exported symbols, parameters, interfaces, comments, doc.go text, PATTERN files, skills or stencils still exist only for, or describe, a supervisor, host exits, a grant list, a hub inside or outside a confinement, or a deploy stop action?"
  - "Removed tests: among the trimmed test files outside areacli and areaengine (creelcli, creelengine, slackengine, githubclient, lymtemp, hubgeom, hubregistry, claudeengine, cmd/lym), did any test or assertion that covers surviving behaviour go with the area cases, and do the remaining tests still check what their names say?"
  - "Loosened checks and late fixes: do the changes to cmd/lym test tables and limits, wiring seam tests and the reed group's pre-run skip (commits 92cefb2f4 and 2deba5a46) weaken any gate or change behaviour from the base?"
  - "Existing state on a machine or hub: how do leftover area config keys, run settings, per-machine files, registry entries and stop records behave after the change, and does that match the commit message's claims?"
  - "docs/research preambles: are the edits from commit 84a4a936d consistent with the record's ruling that research reports stay as dated records, and are the statements they now make true?"
---

Seeded from the decision record's Goal, the commit messages and the diff's file list.
No plan was read, and no finding has been judged.
