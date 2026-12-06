---
round: 1
focus:
  - "internal/shuttlecli/hookweb.go and internal/shuttleengine/claudeengine/weblog.go: does the hook stay a log and never a barrier on every path (bad JSON, missing fields, hub not found, append failure), with exit status and output that cannot deny the tool call?"
  - "internal/shuttleengine/claudeengine/settings.go and testdata/settings-golden.json: is the PreToolUse entry matching WebSearch|WebFetch present for both a run's and an opened session, marked async, and does it leave existing hook entries unchanged?"
  - "Claude parser fallback to the whole tool input when `query` or `url` is missing: does it log something useful without leaking unrelated tool input, and is the fallback stated honestly given the board entry says the field names are unconfirmed?"
  - "internal/hubevents/record.go AppendWeb: does it take the board write lock, prune by the event retention bound, commit the web log alone, and leave digests untouched, as the board entry's 'beside the event record' asks?"
  - "internal/hubevents/replayer.go: does the web log merge by line id on a diverged commit without losing or duplicating lines, and is the shared claim logic with the event record still correct?"
  - "internal/hubevents/event.go session key: is it backward compatible for event lines already written, and does any other binary read the record format (merge-danger door and blast radius in summary.md)?"
  - "Which actor and slug the hook records (strand as actor, strand's task as slug): does it match the board entry's 'by which session and run'?"
  - "PATTERN.md, pattern/PATTERN-hub-events.md and pattern/PATTERN-sole-parsers.md, docs/overview.md and the research doc edits: do documents that the diff changes name the tooling that wrote the change rather than their own subject?"
  - "Tests in hubevents_test.go, hookweb_test.go and weblog_test.go: against test economy, any duplicated coverage, tautological expected values, or per-helper tests the public surface already covers; and is any behaviour that loses data or corrupts the record left unpinned?"
---

The board entry is the whole answer key: no plan, no Scope or Decisions sections.
Mechanical gates cover build, tests and comment line breaks, so none of those are focus items.
