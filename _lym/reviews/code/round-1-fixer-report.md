---
dispositions:
  - id: F1
    disposition: deferred
    reason: "Whether a lym-launched Codex session has a web search tool, under what name, and whether Codex's PreToolUse hooks fire on it could not be established. The repository's Go code and docs name no Codex web tool, and a read of the installed Codex 0.170.0 binary's strings showed hook event names but nothing tying a hook to a web search call. A hook built on a guessed tool name would log nothing and claim parity. What closes it: the parent decides between accepting the Claude-only gap, now stated plainly in the change description's Claude-only decision as unconfirmed, or ordering a probe of a real Codex session's web call and hook input, after which the hook and the WebLookupParser on the Codex engine can be built."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F2, F5, F7 (one group: they share `weblog.go`, `weblog_test.go` and the change description), commits `8e7043a3f` and `07807fadc`.
  - F2: Claude Code's hooks reference was fetched twice and its PreToolUse input section read verbatim.
    It names WebSearch's `query` and WebFetch's `url`, so the json tags stay.
    `WebLookup`'s doc comment now says the hooks reference names both fields, in place of the renamed-field rationale; the whole-input fallback stays.
    The change description's decision is now "Fields confirmed verbatim".
    The last 20,063 characters of the page were not read, and the description says only that the PreToolUse input section was.
  - F7: `WebLookup` sets the target to `null` when it is still empty after the whole-input fallback, which happens only when the call has no `tool_input`.
    `TestWebLookup` gains the row `ASearchWithNoToolInputLogsNull`.
    Red-checked: with the `null` branch removed, `TestWebLookup/ASearchWithNoToolInputLogsNull` failed at `weblog_test.go:60` with an empty target.
  - F5: deleted `TestWebLookupHook_RidesEverySettingsDocument`.
    `checkOpenCreelFiles` now asserts that the one PreToolUse entry's matcher is `webLookupMatcher` and that its one hook has `webLookupHookCommand()` and async true; its hook struct gained `Matcher` and `Async` fields, and the comment pointing at the deleted test is gone.
    The `weblog_test.go` header and `TestWebLookup`'s doc comment now describe what the file pins.
    Red-checked: with the web hook entry's `Async` set to false, the four `TestOpenLaunch` subtests that run `checkOpenCreelFiles` failed at `command_test.go:673`.
    The commit carries a `Loosened-Check` line for the deleted test, whose assertions the settings golden and `checkOpenCreelFiles` hold.
- F3 (`_lym/landing/summary.md`, not committed since `_lym` is the loop's): `**Blast radius:** hub`.
  `lym loom validate-description` accepts it.
  The description also now says the Tests bullet's settings golden and `checkOpenCreelFiles` pin the entry, that the hook bullet limits opened sessions to a hub, and that a Codex session has no hook because no source read shows a web tool its hooks see.
- F6, commit `7fcde84e6`: `claudeengine/doc.go` line 367 says every opened session's document in a hub, and line 483 names the web hook beside creel's hook delivery and the session scope; the `docs/overview.md` shuttle paragraph says every Claude run and every opened session in a hub.
- F4, commit `c10da6aaf`: `TestReplayerMergesByLineID` applies a second request holding only a web-log entry, then asserts the event ids equal the merged ids, the `digest.md` bytes are unchanged, and the new web line sits in the web log.
  Red-checked: with `mergeByLineID` dropping every origin line when the commit's bytes are empty, the test failed at `hubevents_test.go:339` (event ids `[]`) and `:343` (the digest re-rendered empty).

Gate: `lym gate test` on `./internal/hubevents` and `./internal/shuttleengine/claudeengine` passed in tier0 after the last code change, `lym loom lint-comments` is clean, and `lym loom validate-description` is ok.

## Self-check

All four forks returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness: no findings.
- fix-consistency, LOW: the `weblog_test.go` header still described the deleted test — fixed (commit `07807fadc`).
- fix-consistency, LOW: `TestWebLookup`'s doc comment omitted the `null` case — fixed (commit `07807fadc`).
- fix-consistency, LOW: the change description's hook bullet still said every opened session, and its parser bullet omitted the `null` fallback — fixed.
- fix-proposal, LOW: the change description said the hooks page was "read whole" — fixed, it now says the PreToolUse input section was read verbatim.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

F1, with the reason in its disposition entry above.
It is a decision for the parent: accept the Claude-only gap, or have a real Codex session's web call and hook input probed first.

## Rulings

None reached this round.
