```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, rerunning the set-premise findings' searches against the fix.

**Findings left unchecked:** none of the set-premised ones (F1, F5, F7–F11). F2, F3, F4 and F6 name a single site each, so they had no set to search.

**Findings**

1. **LOW**: the `MessageContext` doc comment in `internal/batcher/estimate.go` (F9). Its sibling comment for the same key was left stale.
   - The field doc now says one call's context includes "the session's own output that stays in context", and is meant to hold for every profile.
   - `internal/batcher/template.yaml:12` (the `wide` profile) still reads `message_context: 300   # context one message adds: its tool call and output`. That is the old definition.
   - `template.yaml:13` likewise still reads `messages per target a card edits`, while the field doc says "model calls per target a card names".

Nothing else turned up:
- **F1:** every site in webster that replaces a digest or record either carries the gate or writes onto a fresh record with no earlier digest. `failBatch` is the only failed-digest builder.
- **F5, F7, F8, F10:** the searches found no remaining old lead-in, stale `0.55`, `45k` or `42k` figure, three-field report-shape line, or other list of the summary sections.
- **Outside this lens:** Weaver's `resume.go:510` replaces a stopped batch's digest with a synthetic done digest that has no `BatchGate`. Weaver has no batch-gate section, so I don't count it as a member of F1's set.

**Tool calls**
1. `grep` over `internal` for digest and batch-record assignment sites. My context held only webster's and a partial list, with nothing on the Weaver writers after the fix.
2. `grep` over `contracts`, `internal` and the docs for the old report-shape, lead-in, figure and "message" wording. My context had no repository-wide search for these after the fix.
