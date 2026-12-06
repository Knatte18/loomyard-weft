```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens: everything outside the changed lines that the diff's changes force.

**Per change: what reads or asserts it, and whether the diff covers it**

- **`Event.Session` / `eventLine` `session` key:** covered.
  - `knownKeys` builds itself by reflection over `eventLine`, so `session` is never put in `Unknown` (`internal/hubevents/event.go:187-193`).
  - `TestEventJSONKeepsUnknownKeys` gains a row for it.
- **`Recorder.write` / `commit` / `appendLocking` signatures:** covered. They are called only inside the package, and `AppendHeld` was updated.
  - `configcli_integration_test.go:864` checks that an event append commits only `FileRel` and digest.md. The event path still commits exactly those, so it is not stale.
- **`Replayer.Claims` / `Apply` covering the web log:** covered.
  - It is registered in `cmd/lym/main.go:271`, `boardkit.go:34` and the boardengine integration tests, all with the same value type, so none needs an edit.
  - `dobbyengine/reportflush_test.go:178` passes a request without the web log. Its nil before and after leave origin's copy alone, and `readLines` reads a missing file as empty.
- **`lymdirs.HubWebLogFileName` / `WebLogFileRel`:** covered. Only `hubevents` and `lymdirs` name the events directory or its files, so no other reader globs it.
- **New `PATTERN-hub-events` wording:** covered. `PATTERN.md`, its background and `PATTERN-sole-parsers` all change. My directive declares no PATTERN changes, so there is nothing to check under "declared changes landed".
- **Hidden verb `hook-web` (`WebHookVerb`):** covered.
  - `cli.go` skips the pre-run for it and its comment is updated.
  - `docs/overview.md:801` names it beside `hook-edit`.
  - No CLI reference doc lists the hidden hook verbs.
- **`WebLookupParser` capability and the `shuttleengines.WebLookupParser` lookup:** covered.
  - The `shuttleengines` doc is updated.
  - The `shuttleengine` package doc lists no optional capabilities.
  - `codexengine/doc.go` describes only Codex's own hooks.
- **`lymcwd.ResolveWithin` use:** matches `hookpython.go:82` and the `PATTERN-cwd-resolution` wording.
- **PreToolUse entry in a run's settings:**
  - The golden file is regenerated and holds the entry, 16 occurrences.
  - The deny matrix count moves from 11 to 12.
  - The `settingsHooks` doc is updated.
- **PreToolUse entry in an opened session's settings:**
  - `command_test.go` `checkOpenCreelFiles` is updated.
  - `claudeengine/doc.go:367` is updated.
  - Not covered: `claudeengine/doc.go:483`, see Finding 1.
- **Commit messages:** neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed.
  - Only one assertion was relaxed: `len(doc.Hooks) != 2` became `!= 3` together with a new exact PreToolUse count. That is tightened, not loosened.
  - The commit `6e351a1` repeats the "every session, a run's or an opened one" claim, see Finding 1.

**Findings**

1. **LOW**, class `consistency`, location `internal/shuttleengine/claudeengine/doc.go:483` (also `:367`, `docs/overview.md:801`).
   - Summary: the doc's account of an opened session's settings is now stale or overclaims.
   - Line 483 still says an opened session's settings hold "creel's hook delivery and the session scope", leaving out the web hook that `buildOpenSettings` now adds (`settings.go:945`).
   - Line 367 and `docs/overview.md:801` say every opened session carries the web hook. But `doc.go:481` and `:503` say an opened session outside a hub gets a settings.json holding the status line alone, so those sessions carry no web hook.
   - Fix: add "the web hook" to line 483, and make line 367 and the overview line say "every opened session in a hub".

No other member of the affected set was left wrong.

Tool calls:
1. Grepped `knownKeys`, the users of `Replayer` and `DigestFileRel`, the files listing the hook verbs, and the overview's wording about opened sessions. My context lacked the `knownKeys` definition and the code outside the package that reads `hubevents` replay and claims.
2. Grepped the optional-capability docs, the opened-session doc lines in `claudeengine`, and the users of `ResolveWithin`. My context lacked the package docs that might list capabilities and the pattern and docs wording for `ResolveWithin`.
3. Read `claudeengine/doc.go` lines 476–507 because the open-launch section was not in my context.

I created no throwaway repositories.
