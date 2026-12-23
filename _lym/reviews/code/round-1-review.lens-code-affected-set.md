```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning everything the diff's changes force outside the lines it touches.

**List: per change, the set found**

| Change | Set found | Covered |
|---|---|---|
| Machine presence record and its API removed (`Presence`, `ReadPresence`, `WritePresence`, `PresencePath`, `OutcomeTerminal`) | No Go caller is left. Leftover wording in `hubgeom_test.go`, `waitreminder_test.go` and the stand-in inventory. | No: findings 3, 4, 5 |
| `status` field `presence` becomes `away` | `slackcli` status. The search found no other reader. | Yes |
| `EnsureRelay` clears the new `Stopped`; `EnsureRelayWhileAway` honours it | Callers: `slackcli/wiring.go:145`, `orchcli/start.go:625`, `fabriccli/anchordeps.go:303`, `beamcli/dobbydeps.go:978` | Code yes. Help text and change description no: finding 2 |
| `lym slack stop`, `away`, `back` semantics | `overview.md`, `slack-app.md`, `role-slack.md`, the login way-forward texts, and the way forward in `start.go:291` (its only caller is `away`) | Yes, bar finding 2 |
| Turn hook's prompt output reaches the session | `Spec.TurnHookCommand` doc, claudeengine `doc.go`, `orchcli/start.go:229` | Yes |
| `HookOutput` gains the prompt event | Callers `creelcli/hookread.go:139` and `slackcli/hook.go:111`; interface doc in `engine.go` | Doc no: finding 6 |
| Pointers carry the away sentence (`WithPresence`) | `orchcli/start.go:893` and `:911`, `watcher.go:1096`, `watcher_compact.go:54`, `watcher_reload.go:36`, `resumecontext.go:43`, orchengine `doc.go` | Yes |
| Two autonomy buttons become one `auto` toggle; toggle order | `beamcli` toggle and doc, reedengine bar tests, `hub-view.md:164`, `overview.md:1231` and `:2458`, `PATTERN-autonomy-table.md:68`, `PATTERN-hub-view.md:19` | Yes |
| Toggle line's tmux format string | Four recordings under `internal/testkit/tmuxrec/testdata` | No: finding 1 |
| Declared PATTERN changes | None declared, and no PATTERN file changed | Yes |

**Findings**

1. **BLOCKING, consistency**, `internal/testkit/tmuxrec/testdata/session-start-stop.json:230` (also `session-ends.json`, `session-not-started.json` and `session-paste.json`, line 230)
   - Summary: four tmux recordings were edited by hand to hold the new toggle line, which breaks PATTERN-test-stand-ins.
   - Evidence:
     - `pattern/PATTERN-test-stand-ins.md`, "Something outside the repository": "What it answers is recorded from the real thing, never written by hand."
     - `_lym/landing/summary.md`, "To check by hand", says the four were edited by hand and that `TestRecordings_RealTmux` was not run.
     - No commit in the range carries a `Pattern-Departure:` trailer.
   - Fix: record them again with the command in `recordings_realtmux_test.go:30`, which runs that one test.

2. **MEDIUM, consistency**, `internal/slackcli/cli.go`, `stopCmd` help text (about line 578)
   - Summary: the help says the relay stays down until `start`, `away` with the button on, or a slack button press. The change description says until the operator starts it again. Two other paths also clear the stop and start the relay.
   - Evidence:
     - The prime's bring-up calls `EnsureRelay` at `internal/orchcli/start.go:533` and `:625`.
     - The relay restart in an anchor move calls it at `internal/fabriccli/anchordeps.go:303`.
     - The doc of `EnsureRelay` (`internal/slackengine/start.go:115-121`) says it clears the operator's stop, also for "a prime's bring-up".
   - Fix: name the prime's bring-up and the anchor move in the help and the change description, or have those two callers honour the stop.

3. **LOW, consistency**, `internal/hubgeom/hubgeom_test.go:527`
   - Summary: the comment on `TestSlackGeometry` still says the "presence" path lies in the credential directory. That path is gone, and `AwayPath` lies in the hub's Slack directory.
   - Evidence: `internal/hubgeom/slackgeom.go:90`.

4. **LOW, consistency**, `internal/dobbyengine/waitreminder_test.go:56` and `:215`
   - Summary: case names still use the removed model: `TerminalPresenceGetsNone…`, `APresenceThatDoesNotReadGetsNone`, and also `AReturnToSlackRemindsAtOnce…`. The cases now set `r.away`.
   - Evidence: the same lines, and the `Away` seam at `internal/dobbyengine/waitreminder.go:30`.

5. **LOW, consistency**, `docs/research/no-fake-other-modules/mail-board.md`, `slackcli` table
   - Summary: the standing-fakes inventory still lists "Bogus presence file" in `toggle_test.go` as `slackengine`'s presence file, and the note below the table names presence files. The test now writes a malformed away file.
   - Evidence: `internal/slackcli/toggle_test.go:70`. `PATTERN-test-stand-ins.md`, "Standing fakes", points at this inventory.

6. **NIT, consistency**, `internal/shuttleengine/engine.go:290-294`
   - Summary: the `HookOutput` doc describes its text only as creel mail, "the claimed lines joined by newlines". The prompt hook now also passes the away line through it.
   - Evidence: `internal/slackcli/hook.go:111`.

**Tool calls** (4 searches and 2 reads; no throwaway repository created)
1. Searched for presence wording, Slack verb mentions and status-field readers. My context held only partial results outside the diff.
2. Listed removed declarations and readers of the autonomy toggle, to find uses the diff does not touch.
3. Searched users of `HookOutput`, `TurnHookCommand`, `EnsureRelay` and the relay outcomes. My context lacked the full caller set.
4. Searched PATTERN files, `hub-view.md` and claudeengine's `doc.go` for text describing the changed parts, which I had not read for this.
5. Read `orchcli/start.go`'s relay step, the interface docs in `engine.go` and `spec.go`, and `start.go`'s outcome and `EnsureRelay` docs. These callers were one hop beyond the manifest.
6. Searched non-research docs for the bar toggles, and read the preambles of the research files that mention presence, to tell dated reports from a maintained inventory.
