---
round: 2
focus:
  - "internal/viewcli/records.go (readRecords, reviewRecords, markdownFiles, single): does each record name and the round filename shape come from its owner (the loomengine path functions, summaryparser, planparser, partsparser, shedadapters.ParseRoundReviewName) as PATTERN-sole-parsers and PATTERN-code-conventions require, and can the record route read any file outside the task worktree's _lym?"
  - "internal/hubview/runhalts.go (runHalts) against persistMarked in internal/shedengine/persist.go: for a running resumed run, a halt followed by skipped entries and a halt that is still standing, is open, resumed by or went on shown correctly, with the time the run went on?"
  - "Run action buttons (internal/hubview/runrows.go runActions, the run-actions define in templates/runrows.html, internal/viewcli/runs.go readRuns) against the spec's R8: is each of resume, goto, pause, cancel and decision disabled exactly where its own verb refuses, with that refusal as the tooltip?"
  - "internal/hubview/actions.go (checkRunAction) and runrows.go: does the refusal name the true cause and way forward both when the task worktree is absent and when it is present but its seed or recipe does not read?"
  - "The links to the Runs layout (internal/hubview/runspanel.go runsPageURL, readHubBlock in hubspanel.go, the inbox panel's Render in inbox.go, header.html, inbox.html): what does a hub whose view.layouts holds no runs layout get, and does docs/hub-view.md say so?"
  - "The five-second htmx refresh against the run-rows action forms: trace whether a value picked in a form and the busy state survive a refresh."
---

The focus covers the areas the latest review found defects in, plus the one refresh question it reported as untraced.
