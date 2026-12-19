# Card 12 — claude-prepare-flow

**Edit:**
- `internal/shuttleengine/claudeengine#TestPrepare_WritesArtifactsAndReturnsConsistentLaunch`

**Uses:**
- `internal/shuttleengine/claudeengine#Claude.Prepare`
- `internal/shuttleengine/claudeengine#engineWith`
- `internal/shuttleengine/claudeengine#templateConfig`
- `internal/shuttleengine/claudeengine#TestPrepare_ThreadsSpecIntoLaunchCmds`
- `internal/shuttleengine/claudeengine#TestPrepare_WritesTheManifest`

**Intent:**
Make `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` in `settings_test.go` `claudeengine`'s `tier0` `Prepare` flow (D5), rather than adding a new test beside it.
It already runs one `Claude.Prepare` and pins `prompt.md`, `settings.json`, `bash-env.sh` and the launch and resume lines' agreement with them.

Its spec now names skills, an effort and a role and turns the batching nudge on, and from that one prepare it also asserts:
the values Go fills into `settings.json` (the hooks, the env block's prompt-cache TTL and effort, the status line, the scope);
the launch manifest read back through its reader;
and the returned `Launch`'s prompt line.
It asserts values Go fills, never static wording.
Its `//testtiming:keep` reason stays true, since it still pins those contents and the env-file lead on both lines.

`TestPrepare_WritesTheManifest` in `manifest_test.go` and the `TestPrepare_*` tests of `settings_test.go` whose rule an assertion here now holds are judged in card 14 against this flow.
It adds about 0.2 seconds to one `tier0` run.

**ImpactSummary:** One `tier0` test widens; no production code or other test changes.
