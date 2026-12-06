```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's change set for siblings and twins left stale (lens fix-consistency).

**Findings**

1. **LOW** — `internal/shuttleengine/claudeengine/weblog_test.go:1-2`, the file header. The fixer deleted `TestWebLookupHook_RidesEverySettingsDocument`, but the header still says the file pins "the background PreToolUse entry every settings document carries". The file now holds only `TestWebLookup`. Evidence: the header text is in the file as the fixer read it, and the only remaining test is `TestWebLookup`. The entry is now pinned in the settings golden and in `checkOpenCreelFiles`, so the header should name the lookup parsing alone.

2. **LOW** — `internal/shuttleengine/claudeengine/weblog_test.go:13-14`, the `TestWebLookup` doc comment. It lists "the whole tool input when the field is missing", but the new row `ASearchWithNoToolInputLogsNull` pins `null` for a call with no tool input. The comment should name that case too.

3. **LOW** — `_lym/landing/summary.md`, "What changes → The hook" bullet. It still says "Every Claude settings document, a run's and an opened session's, carries a `PreToolUse` entry". F6 corrected the same claim in `doc.go:367` and `docs/overview.md` to "in a hub", so this twin was left stale. The "Claude's parser" bullet also omits the `null` fallback that the "Fields confirmed verbatim" decision now states.

**Checked and consistent**
- `doc.go:367` and `doc.go:483` agree with each other and with `overview.md`.
- `Blast radius: hub` passed `lym loom validate-description`.
- The summary's Tests bullet matches the deletion and the `checkOpenCreelFiles` assertion.
- My one grep of `internal`, `docs` and `PATTERN.md` for other "every opened session" or settings-document claims found no other stale sibling of the web hook.

**Tool calls**
1. Grepped `internal`, `docs` and `PATTERN.md` for other "opened session", "every settings document", "RidesEverySettingsDocument" or "renames" text about the web hook. My context lacked anything outside the files the fixer edited.

I created no throwaway repositories.
