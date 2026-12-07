---
round: 2
focus:
  - "Key name: where is `language.rename_checks` rendered (internal/websterengine/keynames.go, internal/websterengine/renametooling.go, internal/languageconfig), and does each site render it through configengine's key-name helper from named constants, as PATTERN-config-key-names asks?"
  - "Check environment: does the rename check (internal/languageconfig/renamecheck.go) see the same hub env.yaml variables as the implementer strand's pane (internal/hubgeom/hubgeom.go `paneEnv`) on every path that runs it, including the wiring in internal/loomcli/wiring.go and internal/webstercli/wiring.go and any fallback when no runner is wired?"
  - "Refusal text: for a failed, timed-out or signal-killed check, do the error lines of its output and the way forward survive into what the reader sees, both on webster's begin-batch and recover-batch and through Weaver's clipped stuck reason (internal/weaverengine/run.go)?"
  - "Unchecked hubs: when `language.rename_tools` lists a rule and `language.rename_checks` is empty, does the behavior of internal/websterengine/renametooling.go meet the task's ask as the decision record, with its added entries and rulings, now states it?"
  - "Docs and change description: do the doc comment on `ConfigTemplate` (internal/languageconfig/template.go), docs/python-hub.md and _lym/landing/summary.md, its `## Merge danger` section included, match what the diff does?"
---
