```yaml
lens: fix-code-consistency
outcome: reported
```

Lens: fix-code-consistency. I checked whether the change set agrees with its siblings, and reran the searches of the findings whose premise is a set.

**Findings whose set I left unchecked:** none. F2 is the set finding. I reran its search for "beside the config directory" wording, `UserConfigSibling` and the old literal paths across `internal`, `cmd`, `docs` and `pattern`, and nothing is left. Every remaining "lym's config directory" text is about the old place, which is still correct. I also checked the other token-path tests: slackcli's `wiring_geometry_test.go` already sets `XDG_STATE_HOME` and `cli_test.go` builds its own path, and both passed in tier1.

1. **LOW** — `internal/shuttleengine/tenter.go:147-150`, the `checkStart` doc comment. F1 added the area token paths to the probe, but this comment still lists only what the check probed before.
   - Evidence: it reads "It also probes lym's credential directory and everything under it for reading. It probes each token file an older lym left in lym's config directory, and gh's hosts file, the same way."
   - `tentCredentials.paths()` now also probes the area's token directory and file inside an area. Its doc comment was updated, but this one was not.

2. **LOW** — `internal/hubgeom/hubgeom_test.go`, `TestSlackGeometry` and `TestSlackMachine`. The F2 change set `XDG_STATE_HOME` in both tests, so the credential directory now resolves even after `HOME`, `XDG_CONFIG_HOME` and `LOCALAPPDATA` are cleared.
   - The refusal the tests assert now comes from `SlackMachine`'s config-directory check (`slackgeom.go:29-31`), not from a missing credential directory.
   - The test text still says "A machine with no credential directory is refused" and prints "SlackMachine() with no credential directory error". A reader would notice the mismatch.
   - The assertions themselves still hold.

No throwaway repositories were created.

Tool calls:
- grep for stale "beside config" wording and "lym's config directory" texts: the reran F2 search, which my context did not have.
- `tenter.go:140-160` and a list of test files that name token files: `checkStart`'s doc and the remaining token-path tests were not in my context.
- grep of the slackcli tests and the areacli/areaengine docs for credential paths: to confirm the sibling tests and docs agree with the new location.
- `pattern/PATTERN-lym-files.md:74-95` and slackcli's `TokenPath` usage: to check whether the pattern's list of state-directory contents needed the new directory, and the slackcli assertion.
