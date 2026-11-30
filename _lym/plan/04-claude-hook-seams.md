# Card 4 — claude-hook-seams

**Create:**
- `plan:internal/shuttleengine/claudeengine#StampTimeEnv` -> `const StampTimeEnv = "LYM_HOOK_STAMP_AT"`
- `plan:internal/shuttleengine/claudeengine#Claude.stampTime` -> `func (c *Claude) stampTime() time.Time`
- `plan:internal/shuttleengine/claudeengine#Claude.lymPath` -> `func (c *Claude) lymPath() (string, error)`
- `plan:internal/shuttleengine/claudeengine#captureHookCommand` -> `func captureHookCommand(quotedCaptureDir, hookEventName string) string`
- `plan:internal/shuttleengine/claudeengine#addCaptureHooks` -> `func addCaptureHooks(settings []byte, captureDirPosix string) ([]byte, error)`
- `plan:internal/shuttleengine/claudeengine#TestCaptureHook_NumbersConcurrentInvocationsByExclusiveCreate` -> `func TestCaptureHook_NumbersConcurrentInvocationsByExclusiveCreate(t *testing.T)`

**Edit:**
- `internal/shuttleengine/claudeengine#Seams`
- `internal/shuttleengine/claudeengine#Claude`
- `internal/shuttleengine/claudeengine#recordingCommand`
- `internal/shuttleengine/claudeengine#Claude.RecordEdit`
- `internal/shuttleengine/claudeengine#ScrubbedEnv`
- `internal/shuttleengine/claudeengine#Claude.Prepare`
- `internal/shuttleengine/claudeengine#Claude.OpenLaunch`
- `internal/shuttleengine/claudeengine#stampPrintf`
- `internal/shuttleengine/claudeengine#TestRecordEdit`
- `internal/shuttleengine/claudeengine#TestRecordingHooks_AppendStampThenPayload`
- `internal/shuttleengine/claudeengine#TestPrepare_WritesArtifactsAndReturnsConsistentLaunch`
- `internal/shuttleengine/claudeengine/testdata/settings-golden.json`
- `internal/shuttleengine/claudeengine/doc.go`
- `internal/testkit/tmuxkit#ServerEnviron`
- `internal/shuttleengines#TestEnvScrub_MatchesTmuxkitServerEnviron`
- `pattern/PATTERN-test-isolation.md`

**Uses:**
- `internal/shuttleengine/claudeengine#NewForWorktreeWithSeams`
- `internal/shuttleengine/claudeengine#LymBinary`
- `internal/shuttleengine/claudeengine#TestBuildSettings_MatchesGolden`
- `internal/shuttleengine/claudeengine#engineWithAnchor`
- `internal/shuttleengine/claudeengine#engineWith`

**Intent:** Add D3's hook-facing seams to the Claude engine: the `lym` path for hook commands, the hook stamp time for the events recording and `Claude.RecordEdit`, and the capture step.

The stamp time:
- `StampTimeEnv` names the variable, `LYM_HOOK_STAMP_AT`.
  `recordingCommand`'s stamp takes `"${LYM_HOOK_STAMP_AT:-$(date -u +%Y-%m-%dT%H:%M:%SZ)}"` in place of the bare `date` substitution, so the stamp is the variable's value when it is set and non-empty, else `date`'s, in the same RFC 3339 seconds form the signal parser reads.
  Every Claude hook that records an event, the merged creel Stop command among them, stamps through it, since they all build on `recordingCommand`; the Codex engine's own `recordingCommand` is untouched.
- `Claude.stampTime` returns the variable's value parsed as RFC 3339 when it is set and parses, else `c.now()`.
  It reads the variable through an unexported `lookupEnv func(string) (string, bool)` field on `Claude`, nil meaning `os.LookupEnv`, so an in-package test sets the variable on its engine without touching the process environment.
  `Claude.RecordEdit` stamps with it, per the parent's added entry that edit-record stamps join the stamp-time seam; a set but unparsable value falls back to the clock.
- `ScrubbedEnv` names `StampTimeEnv` beside its names today, so reed's server never inherits it.
  `tmuxkit.ServerEnviron` copies the engines' scrub, as `PATTERN-test-isolation` states, so it drops the variable too.
  `TestEnvScrub_MatchesTmuxkitServerEnviron` adds `LYM_HOOK_STAMP_AT=2026-01-01T00:00:00Z` to its environment and asserts `EnvScrub().Apply` drops it, which pins both sides.
  `pattern/PATTERN-test-isolation.md`'s sentence listing the variables the pre-start drops gains the stamp-time variable, a rewrite of that sentence.

The `lym` path:
- `Seams` gains `LymPath string`; `Claude.lymPath` returns it when set, else `LymBinary()`.
  `Claude.Prepare` and `Claude.OpenLaunch` resolve the path through it where they call `LymBinary()` today, so the python guard's live check and the status line run the seam's binary.
  The bare `lym` of the edit-record, batching-nudge and creel commands stays bare, as D2 decides: a replay reaches its `lym` through `PATH`.

The capture step:
- `Seams` gains `CaptureDir string`, set only while recording.
  With it set, `Claude.Prepare` passes the marshalled settings through `addCaptureHooks` after `buildSettings`, as it does the status line, so `buildSettings`' signature stays.
  `addCaptureHooks` appends to every event key of the document's `hooks` object one more entry running `captureHookCommand` for that event, and keeps every other key and entry.
- `captureHookCommand` creates the directory first with `mkdir -p`, and exits 0 at once when the directory then is not a writable directory (`[ -d <dir> ] && [ -w <dir> ] || exit 0`), so a missing or read-only capture directory never spins.
  It takes its number by an exclusive create of the lowest free number:
  `n=1; until (set -C; : > <dir>/$n.claim) 2>/dev/null; do n=$((n+1)); [ $n -gt 100000 ] && exit 0; done`, retrying on the next number when the create fails, and giving up past a bound no session reaches.
  A capture that gives up leaves its hook uncaptured, which the recording `tier3` test sees as a missing hook and records again.
  It then copies its standard input to `<dir>/$n.tmp` and renames it to `<dir>/$n-<event>.json`, so a reader sees a capture file only once it is whole, and it ends `; true`, so a failed capture never shows the session a hook error.
  Concurrent invocations never share a number and take the order of their creates.
- The capture step is the one command recording adds per event, so a recorded session's settings differ from production's by that command alone.

Tests:
- `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` (`tier0`) keeps its sequential flow over `engineWith`, and gains two subtests, each with its own engine and run directories.
  The first carries the D3 assertion:
  an engine built by `NewForWorktreeWithSeams` over `engineWithAnchor`'s anchor with only `LymPath` set to `/seam/lym` mints a session id that passes the UUID shape and differs between two `Prepare` calls;
  its settings' recording commands carry the `date -u` fallback and `LYM_HOOK_STAMP_AT`;
  no hook command names a capture directory;
  its python guard command names `/seam/lym`;
  and its launch line equals the line an engine without seams prepares for the same spec once the session id and run directory are put alike.
  The second sets `CaptureDir` too and asserts every event key holds exactly one command naming that directory.
- `TestCaptureHook_NumbersConcurrentInvocationsByExclusiveCreate` also runs the command once over a capture directory path whose parent is a regular file, and asserts it exits 0 and writes nothing.
- `TestRecordEdit` (`tier0`) gains two rows: `lookupEnv` answering `2026-03-04T05:06:07Z` stamps the record at that time whatever the clock says, and answering `not-a-time` stamps it at the clock.
- `TestRecordingHooks_AppendStampThenPayload` (`tier1`) gains a row that runs the Stop recording command with `LYM_HOOK_STAMP_AT=2026-03-04T05:06:07Z` in its environment, and its stamp line carries that time.
- `TestCaptureHook_NumbersConcurrentInvocationsByExclusiveCreate` is `tier1` and sits in `hookcmd_integration_test.go`, beside the package's other hook command runs.
  It starts three `sh -c` runs of `captureHookCommand` for `Stop` at once, each with its own payload on standard input, and asserts the directory then holds exactly `1-Stop.json`, `2-Stop.json` and `3-Stop.json`, whose contents are the three payloads, each once.
- `stampPrintf`, the settings test's rendering of the stamp, renders the new stamp text, and `testdata/settings-golden.json` is rewritten through `TestBuildSettings_MatchesGolden`'s `-update` flag; the rewrite changes only the stamp text.
  `grep -rn 'date -u' internal --include=*_test.go` and `grep -rln 'date -u' internal/shuttleengine/claudeengine/testdata` found those two; the corpus case `testdata/corpus/hook-capture` holds the old command as recorded text, which stays.

`doc.go`'s seams paragraph from card 3 gains the three seams and the stamp-time variable.
The `tier0` additions add about 0.2 seconds to one `tier0` run.

**ImpactSummary:** The recording hooks' stamp text and the engine's scrub gain one variable, which a production launch never sets, so production stamps are unchanged; two `Seams` fields are read only through card 5's entry point; the golden and two test helpers follow the stamp text.
