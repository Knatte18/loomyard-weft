```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests under the code-tests lens.

**Per critical behaviour, the test that pins it**

- **A web line goes to the web log alone, with its session, and leaves the event record and `digest.md` untouched.** Pinned by `TestRecorderAppends/AWebLineGoesToTheWebLogAlone` (`internal/hubevents/hubevents_test.go:231-260`).
- **The replayer claims the web log and merges a diverged web log commit by line id, without losing or duplicating lines.** Pinned by `TestReplayerMergesByLineID`: the Claims assertion and `wantWeb` (`hubevents_test.go:300-312`). Its second `Apply` checks that a replay origin already holds comes back empty (`hubevents_test.go:316-318`).
- **A replay whose commit carries only the web log leaves the event record and `digest.md` as origin holds them.** No test pins this. Every replay request in the test carries both files (`hubevents_test.go:286-296`). A break here loses or rewrites the event record.
- **The `session` key round-trips, and a line without it stays readable.** Pinned by `TestEventJSONKeepsUnknownKeys/AWebLineCarriesItsSession` and the unchanged rows (`hubevents_test.go:401-403, 421`).
- **The web log is pruned by the retention bound.** It runs through the same `write` prune path as the event record; the record's existing append tests cover that path. Not critical to this lens.
- **The hook can never deny or delay the call: async, output discarded, ends in `; true`.**
  - Run documents: pinned byte for byte by `TestBuildSettings_MatchesGolden` over all 16 deny combinations (`settings_test.go:1193-1200`; the golden holds 16 `hook-web` entries with `"async":true`).
  - Opened document: pinned only by `TestWebLookupHook_RidesEverySettingsDocument` (`weblog_test.go:1136-1168`).
- **The verb exits 0 and its output cannot reach the session on a failure path.** Pinned by `TestHookWebVerb_LogsEachWebLookupInTheHubsWebLog`: it runs outside a hub and expects exit 0 with the verb's report (`internal/shuttlecli/hookweb_test.go:849-851`). Every error path goes through the same `RunE`, which always returns nil.
- **`WebLookup` parsing, including the whole-input fallback.** Pinned by `TestWebLookup` (`weblog_test.go:1089-1132`). This is not data-critical.

**Findings**

1. **MEDIUM, design (test economy, uncovered critical behaviour)**
   - Location: `internal/hubevents/hubevents_test.go:286-296` (`TestReplayerMergesByLineID`).
   - Summary: No test replays a commit that touches only the web log, so nothing catches a change to `Replayer.Apply`'s new per-file loop that rewrites, empties or re-renders the event record when the request does not carry it.
   - Fix: add a second request to `TestReplayerMergesByLineID` that carries the web log alone, and assert the record's ids and `digest.md` are as origin holds them.
   - Evidence: `internal/hubevents/replayer.go` (diff lines 564-591) runs `mergeByLineID` on the event record with nil bytes whenever the request lacks it.

2. **MEDIUM, design (test economy: narrow test that broad tests already hold)**
   - Location: `internal/shuttleengine/claudeengine/weblog_test.go:1136` (`TestWebLookupHook_RidesEverySettingsDocument`).
   - Summary: The run-document half repeats `TestBuildSettings_MatchesGolden` (`settings_test.go:1193`), which already pins the exact web-hook entry, command and `"async":true` in every run document. The opened-document half belongs in `checkOpenCreelFiles`, which `TestOpenLaunch` runs (`command_test.go:719, 862-866`) and which already counts the opened document's single `PreToolUse` entry.
   - Fix: drop the test. Assert the opened document's web-hook command and `async` inside `checkOpenCreelFiles` beside the count it already makes.
   - Evidence: `command_test.go:864` says in a comment that the new test pins what that check could hold.

**Tool calls**
1. `grep` for the settings golden test name, the opened-session tests and the replay `Empty` assertions: my context lacked the golden test's name and scope and `checkOpenCreelFiles`' caller.
2. Read `settings_test.go` lines 1160-1200 and `hubevents_test.go` lines 310-325: to confirm the golden covers every deny combination byte for byte, and how the replay test checks idempotence.

I created no throwaway repositories.
