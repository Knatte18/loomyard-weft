---
round: 2
focus:
  - "Shared names across internal/viewcli/open.go, internal/hubview/server.go, internal/hubview/pages.go and internal/hubview/hubspanel.go: is each of the loopback address, the server origin, the hubs form field name and the layout page URL defined once, with every writer and reader using that definition, as PATTERN-code-conventions asks?"
  - "Layout-name refusals in internal/hubview/pages.go, internal/hubview/layout.go and templates/frame.html: what does a user see for a config with layouts `Now` and `now`, and for a first layout with no name, on /h/<shortname> and on each tab? Does that match card 3 and docs/hub-view.md, and does a test drive it?"
  - "The open command in internal/viewcli/open.go and internal/viewcli/hubs.go: for a hub with no shortname or no prime, a spawned server that exits at startup, and a server that is shutting down, are the stated cause and way forward true, and does any spawn or poll path added there hold within its time bound and report whether it started a server?"
  - "Refusal pages and tile config in internal/hubview (pages.go, templates/refusal.html, templates/frame.html, layout.go) and internal/viewconfig/config.go: can a user reach another hub from a refused hub's page, does a refused panel refresh leave the page title alone, and is a misspelt or out-of-range tile key refused rather than silently accepted?"
---

The focus points at the areas where round 1 raised findings, so a fresh reviewer can judge the text that the fixes change.
