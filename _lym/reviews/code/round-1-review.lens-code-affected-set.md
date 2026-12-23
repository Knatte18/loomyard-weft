```yaml
lens: code-affected-set
outcome: reported
```

Task: find everything outside the touched lines that the diff's changes affect, and check whether the diff leaves any of it wrong.

**Affected set, per change**

1. **Recording `testdata/session-ends.json` and its map entry removed: covered.**
   - `git grep` finds no `session-ends` in any Go file, stencil, spec or pattern file. The one hit is a task slug in `docs/research/tokens/review-spend-2026-12-10/fixer-sessions.tsv:174`, a historical record.
   - Users that name a recording use only the kept ones:
     - `landingshed/prreview_session_test.go:27`
     - `loomcli/prreview_mail_integration_test.go:249` and `loomcli/notifystamp_integration_test.go:76`
     - `creelcli/delivery_test.go:211,364,389`
     - `envkit/envkit.go:170`
     - `battencli/beamflow_integration_test.go:429`
     - `tendercli/cli_test.go:159`
   - `replayRunningStrand` takes its name from a constant, `session-start-stop`. No caller builds a name.
   - `recordings embed.FS` is read only by name in `Embedded`. Nothing ranges over it or counts it, and the `testdata/*.json` glob still matches three files.
   - The two tests that range over scenarios take their set from the map, so they need no other edit.

2. **`world` replaced by `*tmuxrec.Session` in `scenario.run`, `reading` and `listedStrands`: covered.** All callers are in the package's test files and are converted. "Session world" in `session.go:1` means the built session, not the removed type.

3. **`endProcess`, `wait`, `paneEndPolls` and `paneEndPoll` removed: covered.**
   - No reference is left. The `endProcess` symbols in `gatecli` and `runproc` are unrelated.
   - The `time` and `proc` imports are gone from `recordings_realtmux_test.go`. `proc.KillPID` keeps its production callers in `reedengine/lifecycle.go` and `pairteardown/loop_linux.go`.

4. **No recorded reading holds a dead strand any more: covered.**
   - The remaining recordings hold only `"live": true`. The `Live` fields and `checkListingAgrees` are still used, and their comments make no claim about an ended process.
   - A dead pane in the server listing is still asserted over real tmux in `serverflow_integration_test.go:592,610`.
   - The lost check that listing and status agree on an ended strand is named in the change description, and the removed subtests are named in the `Loosened-Check:` trailer.

5. **Docs and rules: covered.**
   - The package doc (`tmuxrec.go:1-24`), `docs/overview.md:2931` and `loom-landing.md:33,193` list no scenarios and stay true.
   - `PATTERN-test-stand-ins` still holds: each remaining recording has its tier0 replay and its tier2 contract test. `PATTERN-test-speed`'s test count does not rise.
   - No PATTERN change is declared and no stencil is changed.

6. **Commit message: covered.** Its claim of 0 uses outside the package matches the search. It carries no `Pattern-Departure:` trailer and needs none.

**Findings:** none.

**Tool calls**
- One combined search over stencils, specs, config files, recording-count wording and the remaining recordings' `live` values. The earlier searches had not covered the `_bolt` specs and stencils or those values.

No throwaway repository was created.
