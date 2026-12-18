```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the changed record text agrees with its sibling decisions, criteria, Scope lines, Notes and the support log.

- **MEDIUM**: the changed D5 TypeScript bullet contradicts the unchanged part of the D5 acceptance criterion.
  - The bullet now reads: "the row's session setting `npm_config_cache=~/.npm/agent-sessions` stays for untented sessions; the tent block's value wins in a tented start".
  - The criterion still says "an untented session's environment carries none of them" (none of the tent settings).
  - `npm_config_cache` is now both a tent-setting variable and a session-setting variable. So an untented TypeScript session does carry `npm_config_cache`, with the session value.
  - A row asserting the variable is absent would fail. The criterion should say an untented session carries no tent-setting *value*, or should carve out a variable that a session setting also sets.
  - Evidence: `internal/langtable/languages.yaml:257-264` and the D5 override sentence the fix added.
- **LOW**: Scope In was not updated when D4's Codex mechanism changed.
  - Scope In still reads "The Codex engine's writable roots in `internal/shuttleengine/codexengine/template.yaml`."
  - The rewritten D4 now also changes the Codex Prepare path, `readyHome` in `internal/shuttleengine/codexengine/codexengine.go`, so it can add the per-hub cache.
  - Scope In names only the template.
- **LOW**: a Notes line is stale against the re-sourced D4.
  - The note reads: "`internal/tenting/tenting.go` creates the Go caches from `env.set` today; D4 replaces that source".
  - D4 now names `createGoCachesAhead` in `internal/shuttleengine/tenter.go` as a second site that takes the new source.
  - The env.set reader it calls, `CreateGoCaches`, lives in `internal/tenting/grantssections.go:80`, not `tenting.go`.
  - The note names neither of these.
- **LOW**: the support log disagrees with the D2 criterion's new tier.
  - `_lym/discussion/support-log.md:41` still records "Fixed: tier 2 in `internal/tenting`".
  - The D2 criterion now prescribes tier 1, so the log and the record disagree on D2's tier.

Further tool calls:
- One grep of `_lym/discussion/support-log.md` for terms the fix changed (agent-sessions, tier 2, writable_roots, missinglayer, fallback, budget, etc/npmrc). My context did not hold the support log.

I created no throwaway repositories.
