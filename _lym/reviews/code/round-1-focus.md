---
round: 1
focus:
  - "internal/hubview/gateruns.go and gateruns.html: does the gate panel show only the page's hub, and are ended runs bounded by a short window and a small cap with failed or blocked runs first? Check the ordering and cap are applied in the right order and that the rewrite drops no live-run behaviour."
  - "internal/gatecli/farmthrottle.go, internal/viewcli/farm.go, internal/hubview/farm.go and farm.html: does the farm panel list every machine of the user, give a machine with no record of this hub its own state naming the pair command for this hub, and show an unreadable record as an error and never as unpaired? Check that no read failure is still skipped in silence."
  - "internal/viewcli/runs.go, internal/hubview/inbox.go, inbox.html and actions.go: is only SessionCauseAsk counted and listed in the inbox and in OperatorCount, with SessionCauseAwaitingInput excluded? Does an asking item now have a working way to its session, such as opening its pane, and is that action safe for a prime session with no slug?"
  - "internal/hubview/farm.go and internal/farmlisten state use: is a listener that is not running (idle until the next gate) told apart from one that runs and cannot reach the farm, and is 'farm down' said only for the second? Check the header (header.go, header.html) for the same distinction."
  - "Tests against the four fixes: do the changed and new tests in hubview, gatecli and viewcli still check what their names say, and does each fix have a test that would fail without it? Check for loosened assertions."
  - "docs/hub-view.md and internal/hubview/doc.go: do they match the new behaviour of all four panels, and do the comments follow the repository's comment conventions?"
---

Seed focus drawn from the Goal section's four Seen items and their Change bullets. The record has no Scope, Decisions or Acceptance sections, so the Goal is the answer key.
