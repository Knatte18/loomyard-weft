```yaml
lens: coverage
outcome: reported
```

Task: a coverage-lens review of the plan (overview and cards 1–12) against the decision record's decisions, its criteria and the branches the cards add.

**MEDIUM — D2 criterion (recorder refusals), Card 8 `TestRecorder_Check`: three refusal branches have no row.**
- Card 8's Intent declares "any other ref change" and "a commit with more than one parent", and its refusal rows cover neither.
- The pass case "a merge's index the session leaves as it found it is no refusal" (D2) has no pass row. `conflict-resolved` is exactly that case, so only the tier3 run would show a wrong refusal.
- Evidence: card 8's refusal and pass row lists; D2 at decision-record.md:86-91.

**MEDIUM — D2 recorder capture (watch, snapshots, effect kinds): no tier0 row checks the Recording it produces.**
- `TestRecorder_Check` runs `Check` alone, with no tmux call and no capture file.
- Nothing pins these branches:
  - a capture file becomes a hook effect with its sequence number;
  - a snapshot happens at each tmux call and at each new capture file;
  - an effect takes the offset and the following call or hook;
  - a new single-parent commit becomes a commit effect;
  - a config-directory change becomes a provider-file effect;
  - a write then restored leaves no effect.
- Only the tier3 run reaches them. Evidence: card 8, its "Taking the session" bullets against the `TestRecorder_Check` rows.

**MEDIUM — Constraints secret sentence plus the added entry "Secret refusal matches each value raw and JSON-escaped": wrong operands and an untested branch.**
- The added entry matches each string value of the credentials file. Card 8 narrows that to the values "whose key names a token".
- The record names "the value of an account environment variable the engine reads". Card 8 uses a kit-chosen list (`ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `CLAUDE_CODE_OAUTH_TOKEN`) read from the recorder's environment, which is not what the engine reads (accountenv.go reads only `CLAUDE_CONFIG_DIR`).
- No row reaches the environment-variable branch, and no row covers a secret inside a tmux answer or a provider file.
- Evidence: decision-record.md:295-297 and :314-318; card 8's secret bullet and its rows.

**MEDIUM — D4 effect timing: no row would fail if effects fired only when the replay passes a call.**
- D4 says an effect fires when the replay passes the call it preceded or when the clock reaches its offset, whichever comes first.
- Card 12's `ReachesAnEffectBetweenCallsBeforeTheNextCall` checks the Stop record at the next tmux call. The "fire before the next call" branch alone satisfies that, so a world that never fires on the clock still passes.
- The criterion's point, that an effect reaches the wait loop between calls, needs a check made while the loop sleeps, not at the next call.
- Evidence: D4 at decision-record.md:178-179; card 9's effect bullet; card 12's row.

**MEDIUM — Added entry "Hook snapshots and their order against file effects": the order is never pinned.**
- That entry's rationale is that an after-edit hook replayed before its write hashes the old content.
- Card 12's `RunsTheWorldsLym` asserts only that an edit record exists and carries the replay clock's stamp. It does not assert that the record's `content_hash` equals the hash of the recorded resolved content.
- A replay that fires the hook before its file write would still pass.
- Evidence: decision-record.md:277-281; card 12's `RunsTheWorldsLym` row.

**MEDIUM — D4 derived bindings: the derived values are never bound.**
- D4 binds the encoded project directory (derived from the bound cwd by the engine's rule through `internal/shuttleengines`), the registry file name and the pid, and the transcript path in hook payloads. It also binds strand names and guids.
- Card 11 builds the bindings from "directories, reed's session name, shortname, slug, the world's session id and run id, config directory, home and `lym` path". It has no project directory, strand names or guids.
- Card 9 never says it derives the project-directory binding through `shuttleengines.ProjectDir`. Card 7 only declares the placeholder constants.
- So the "differs in every placeholder" check in card 12 may pass over an incomplete set.
- Evidence: decision-record.md:156-166; cards 7, 9 and 11.

**MEDIUM — D3 "provider home ... for every reader": the `Home` seam has no row.**
- Card 3's test sets both `Home` and `ConfigDir`. With `ConfigDir` set, `knownConfigDirs` returns that directory alone, so `Claude.homeDir` returning `seams.Home` is never observed.
- Neither `loadConfigUnder`'s `~/` validation against the seam's home nor the default directory in `resolveLaunchAccount` is reached.
- Evidence: card 3's readers bullets against `TestNewForWorktreeWithSeams_ReachesEveryProviderRead`'s rows.

**MEDIUM — D3 runner sleeps (Card 1): no row would fail if a helper ignored its clock.**
- Card 1 plans no new assertion. If `playInputsSent` or `requireReadyAgentPane` kept a real `time.Sleep`, every test would still pass, only slower.
- A row is needed that drives a send with `SettleMS` (and a probe retry) and asserts the fake clock advanced by that duration.
- Evidence: card 1's Intent ("adds no test").

**MEDIUM — D4/D5 tier0 reader test (Card 10): it has no floor, so it passes vacuously forever under the fallback.**
- The test loops over `Names()`, and card 10 says it holds no case before card 12.
- Under the recording fallback, the D4/D5 tier0 criterion is never exercised, and nothing fails when no recording exists.
- A floor (fail unless at least one recording exists) or an explicit statement tied to the fallback is missing.
- Evidence: card 10 ("Before card 12 lands its recording the loop holds no case"); decision-record.md:356-358.

**MEDIUM — Card 12 `RunsTheWorldsLym`: `t.Setenv` can panic.**
- Go panics on `t.Setenv` when the test or any ancestor called `t.Parallel`. The card makes only the row non-parallel and does not say `TestConflictResolved_Replays` itself stays serial.
- As written, the D2/D5 "world's lym" criterion row may panic instead of passing.
- Evidence: card 12's row text ("set with `t.Setenv`, so this row is not parallel").

**MEDIUM — Cards 9 and 12 disagree: the cut rows need a world option card 9 never declares.**
- Card 12's cut rows "tell the world to expect unanswered calls". Card 9's `WorldOptions` field list has no such option.
- The cleanup branch that fails the test on unanswered calls, naming each, also has no row.
- Evidence: card 9's `WorldOptions` bullet; card 12's last line.

**MEDIUM — D2 commit effect in replay: never reached in this part.**
- Card 9's replay path that hands a commit effect to the `Committer` has no row. `conflict-resolved` neither stages nor commits.
- The world code lands untested until the landingshed part.
- Evidence: card 9's effect bullet; D6 at decision-record.md:224-225.

**LOW — Card 9 spawn failure branch: no row.**
- A hook command that fails or passes its one-minute bound is reported with its output. No row reaches this.

**LOW — Card 5 `ReplayHookCommands` undecodable-settings branch: no row.**
- The error for a settings file that does not decode has no row; only the missing-file error does.

**LOW — Card 9 spawn environment drifts from D5.**
- D5 names exactly `HOME`, `CLAUDE_CONFIG_DIR`, the stamp-time variable and `PATH`.
- Card 9 passes the whole test-process environment plus those, and adds `CLAUDE_PROJECT_DIR`. Neither departure is recorded or bounded.
- Evidence: decision-record.md:214-216.

**LOW — D2/D5 "starts neither creel's mail verb nor its waiter": the mail-verb half is argued, not observed.**
- Card 12 asserts that no flag exists, which shows only the precondition of the guard.
- The waiter half rests on `Spawned`, which lists only the top-level `sh -c` commands, not what the merged Stop command started.

**LOW — D4/D6 source fields: no card fills or checks the Claude version.**
- No card says who fills `Source`'s Claude version (for example a `claude --version` read in card 11), and no test asserts the source is complete. Only card 12's hand reading covers it.

**LOW — Goal Delivers ("tmuxrec's call matching ... exported").**
- Card 6 exports `Bind`, `Placehold`, `RecordingFor` and `Next`, but no matching helper.
- That is acceptable only if llmrec never matches calls itself. Card 9 relies on `Replay` alone; the plan does not say so.

**LOW — Recording fallback.**
- Under the fallback, card 12's replay test is dropped too. That loses every D4 tier1 criterion row (unanswered call, out of answers, effect between calls), not only the recording.
- The overview's fallback decision does not say so.

No further tool calls made.
