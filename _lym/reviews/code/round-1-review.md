---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/shuttleengine/codexengine/command.go:290
    summary: Codex sessions get no web hook while every Claude session of the same role does, against PATTERN-engine-parity and the entry's demand that everything an agent searches for or fetches is logged.
    fix: "In codexengine, give a Codex session the same web hook through its own channel. Where command.go builds preToolUse (around line 290), append a PreToolUse entry with the hookEntry helper, matched to Codex's web search tool name and running `lym shuttle hook-web codex` the same never-blocking way as the Claude command (output discarded, ending in `; true`). Implement shuttleengine.WebLookupParser on the Codex engine so shuttleengines.WebLookupParser(\"codex\") resolves, parsing Codex's hook input into the query, or the URL, and the session id. Add the Codex row to TestWebLookup's counterpart in codexengine. Unverified: I could not read whether a lym-launched Codex session has a web search tool, under what tool name, or whether Codex's PreToolUse hooks fire on it; codexengine's Go code names no web tool. If Codex's hooks cannot see such a call, no hook can be built: then say so in `_lym/landing/summary.md`'s Claude-only design decision, citing the source that shows it, in place of the current bare claim, and this finding becomes the parent's decision to accept the gap."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/claudeengine/weblog.go#WebLookup
    summary: The entry asks the run to confirm the `query` and `url` hook-input fields first; the diff confirms neither and adds a whole-input fallback in place of the confirmation.
    fix: "Confirm WebSearch's `tool_input.query` and WebFetch's `tool_input.url` from a verbatim source, Claude Code's hooks reference page read whole (its PreToolUse input section for these tools), not a summary. If they hold, state that confirmation in WebLookup's doc comment in place of the 'a field Claude Code renames' rationale, and in `_lym/landing/summary.md`'s 'Fields read from a summary' decision. If a field differs, change the json tag in the fields struct of WebLookup and the rows of TestWebLookup and TestHookWebVerb_LogsEachWebLookupInTheHubsWebLog to the confirmed name. Keep the fallback either way."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: "The change description's blast radius `hubevents` names less than the diff can break: it also rewrites every Claude session's settings document and the Bolt replay path."
    fix: "In `_lym/landing/summary.md`'s `## Merge danger` section, change the line to `**Blast radius:** hub`, since a wrong change breaks every Claude session's settings (claudeengine buildSettings and buildOpenSettings) and the Bolt replay of the event record (hubevents Replayer.Apply), not hubevents alone."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/hubevents/hubevents_test.go#TestReplayerMergesByLineID
    summary: No test replays a commit that carries only the web log, so a break of Apply's new per-file loop that rewrites or empties the event record, or re-renders digest.md, when the request lacks the record goes uncaught.
    fix: "In TestReplayerMergesByLineID, after the existing replay assertions, apply a second fabriclayout.ReplayRequest on the same dir whose Files hold only a hubevents.WebLogFileRel entry adding one new web line, and assert that ReadSpan's event ids still equal the merged ids the test already checks, that the digest.md bytes are unchanged from before the second Apply, and that the new web line is in the web log. Unverified: that this assertion fails once Apply's record pass is broken, for example by writing the record when its request entry is absent."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/shuttleengine/claudeengine/weblog_test.go#TestWebLookupHook_RidesEverySettingsDocument
    summary: The test's run-document half repeats TestBuildSettings_MatchesGolden, which pins the exact web-hook entry with async true in every run document, and its opened-document half belongs in checkOpenCreelFiles, which already counts that entry.
    fix: "Delete TestWebLookupHook_RidesEverySettingsDocument from weblog_test.go. In command_test.go's checkOpenCreelFiles, beside the `len(doc.Hooks[\"PreToolUse\"]) != 1` check, assert that the one PreToolUse entry's matcher is webLookupMatcher and its one hook has the command webLookupHookCommand() and async true, decoding async through the hook struct checkOpenCreelFiles already uses or a map; drop the comment that points at the deleted test. Unverified: that checkOpenCreelFiles' decoded hook type carries an async field; if it does not, decode that entry as a map."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/claudeengine/doc.go:483
    summary: The open-launch paragraph still lists only creel's hook delivery and the scope in a hub session's settings, and doc.go:367 and docs/overview.md say every opened session carries the web hook though an opened session outside a hub gets the status line alone.
    fix: "In claudeengine/doc.go line 483, make the sentence read that an engine told a board directory writes a settings.json holding creel's hook delivery, the web hook and the session scope. In doc.go line 367 and in the docs/overview.md shuttle paragraph that names hook-web, say every opened session in a hub carries the web hook, in place of every opened session."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shuttleengine/claudeengine/weblog.go#WebLookup
    summary: A WebSearch or WebFetch call whose tool_input is missing or null logs a line with an empty what, though the doc comment promises the whole tool input stands as the target.
    fix: "In WebLookup, after `lookup.Target = compactJSON(input.ToolInput)`, when the target is still empty set it to the literal `null`, the JSON of an absent input, so the line shows the input was missing; add a TestWebLookup row with tool_name WebSearch and no tool_input whose want Target is `null`."
---

The diff builds the web log, the Claude hook and the verb as the entry asks, and every path of the hook stays a log and never a barrier.
It falls short in three places: Codex sessions get no hook, the hook-input fields were never confirmed, and the change description understates the blast radius.

### [BLOCKING] Codex sessions carry no web hook

**Location:** internal/shuttleengine/codexengine/command.go:290
**Issue:** PATTERN-engine-parity says a session on one engine gets every hook a session of the same role gets on another, each through its own channel.
After this diff every Claude session carries the web hook (`buildSettings`, `buildOpenSettings`), and the Codex PreToolUse assembly at `codexengine/command.go:290-303` adds none.
The board entry asks that everything an agent searches for and fetches be logged.
The change description's "Claude only" decision rests on no shown fact that a Codex session has no web tool to hook.
The edit hook sets the precedent: it rides both engines, with `apply_patch` on Codex.

### [MEDIUM] The hook-input fields were never confirmed

**Location:** internal/shuttleengine/claudeengine/weblog.go#WebLookup
**Issue:** The entry's Probed section says the run confirms `query` and `url` first, since they were read through a summary.
Commit `6e351a1b3` and the change description both say the fields are still the summary's.
The whole-input fallback softens a wrong name but does not confirm it.

### [MEDIUM] Blast radius names one module

**Location:** _lym/landing/summary.md
**Issue:** A wrong change here breaks every Claude session's settings document and the Bolt replay of the event record, not `hubevents` alone.
The door `one-way` is right, since another machine's older binary meets a Bolt file its replayer does not claim.

### [MEDIUM] Replay of a web-log-only commit is unpinned

**Location:** internal/hubevents/hubevents_test.go#TestReplayerMergesByLineID
**Issue:** `Replayer.Apply` now runs the record's merge with nil bytes when the request lacks the record.
Traced by hand it leaves the record alone, but no test fails if that pass starts rewriting the record or re-rendering `digest.md`, which would corrupt the event record.

### [LOW] The settings-document web hook test is redundant

**Location:** internal/shuttleengine/claudeengine/weblog_test.go#TestWebLookupHook_RidesEverySettingsDocument
**Issue:** The settings golden pins the run document's web entry byte for byte across every deny combination, and `checkOpenCreelFiles` already inspects the opened document's PreToolUse entry.

### [LOW] The open-launch docs are stale or overclaim

**Location:** internal/shuttleengine/claudeengine/doc.go:483
**Issue:** The open-launch paragraph omits the web hook.
Line 367 and the overview say every opened session carries it, though one outside a hub gets the status line alone.

### [LOW] A missing tool input logs an empty target

**Location:** internal/shuttleengine/claudeengine/weblog.go#WebLookup
**Issue:** `compactJSON(nil)` returns an empty string, so a line with no tool input carries no target and no sign of why.

## Rejected

- Duplicate of the actor rule: `webLookupDraft` repeats `hubevents.ActorFromEnv`'s fallback, but it needs the strand for the slug too, so passing it in is sound.
- Strand variable leaking into `TestHookWebVerb_LogsEachWebLookupInTheHubsWebLog`: the gate strips `LYM_STRAND_NAME` from a test run (`gatecli/run.go` `gateEnv`, `verifytree/verify.go`), so the `operator` actor is stable.
- Bare `lym` in the hook command: the batching and edit hooks name lym the same way, and the command discards every failure.
- Code-scope's Codex finding: merged into F1.
