```yaml
lens: interactions
outcome: reported
```

**Findings — interactions lens**

1. **BLOCKING — D2 × D4: the real hook stamp time and the replay clock run on two different times.**
   D2 replays each hook through the run's own `settings.json` commands; `recordingCommand` writes the stamp line with `at` from the live machine time at replay. `claudeengine/signals.go` copies that stamp into `signal.At`, and `shuttleengine/dialog.go`, `editloop.go` and `activity.go` compare `signal.At` with the runner's clock. D4 sets that clock to the recorded call times, in the past, so every replayed signal looks far in the future relative to the clock: dialog, edit-loop and activity decisions differ from the recording, and D4's stated purpose ("the clock keeps the runner's time terms where they stood when recorded") is broken by D2. The record must settle one time base (e.g. the replay clock reads real time offset from the recorded start, or the stamp is bound to the recorded time).

2. **BLOCKING — D2 × D4: effects fire only when a tmux call arrives, but the wait loop can need an effect before it makes one.**
   D2 places each effect before the tmux call it preceded; D4 applies it only when the replay reaches that call. The wait loop polls `events.jsonl` every tick (`pollEventsTick`) and calls reed only every `LivenessEveryNPolls` ticks (and on capture paths). When recording, a Stop hook can land between ticks and be read at a tick that makes no tmux call; the run then ends done and the next tmux call is the teardown. In replay that Stop is placed before the teardown call, which comes only after the loop sees done — which it never does, because the Stop never fires. The run sleeps on the replay clock to its deadline: every conflict-resolved and fixer replay ends in timeout. Effects need a trigger the loop always reaches (the clock's sleep or the events read), not only tmux calls.

3. **BLOCKING — D2 × D5 bound: "every command the run's settings.json declares for that event" runs creel's commands too.**
   `settings.go`'s Stop command runs `creelStopDelivery` (pipes the input to `lym creel` mail when a strand flag exists), and the idle waiter hook runs `lym creel hook-wait claude` with a one-day timeout (`creelWaitTimeout`). D5's exemption bound ("hook commands of a run's own settings.json") lets both through, so a replay could deliver creel mail in a test hub or block on the waiter up to a day — the latter breaking PATTERN-test-speed's "no test waits out a production duration". The record must state which hook steps replay runs (the events recording, `hook-edit`, `hook-batching`, not creel delivery or the waiter) and what bounds them.

4. **MEDIUM — D4 × D6 × D7: only paths, session id and `lym` path are placeholders.**
   D6 records `conflict-resolved` in `mergeresolve`'s fixture and D7 replays it in `loomcli`'s queue hub. Strand names, the worktree base name (reed's session name), the slug and the shortname go into reed's `new-window` and other tmux args and differ between those fixtures; under D4's strict matching every such call goes unanswered. The record must either name these as placeholders bound from the consumer's geometry, or require the scenario to fix them so both fixtures use the same names.

5. **MEDIUM — D3 × its D3 acceptance criterion: the tier0 test cannot run as stated.**
   The criterion asks a set built with no caller seams to launch "as today". Today `claudeengine.LymBinary` defaults to `selfexec.LymBinary`, which refuses a test binary — why `claudeengine`'s own testmain overrides the var — so a seam-free Prepare in a test fails before the launch command. The criterion has to name what it holds fixed (lym path filled, the other D3 seams unfilled).

6. **MEDIUM — D6 × D7: the real fixer scenarios may not reproduce the outcomes the current rows assert.**
   `spentFixerSeats` writes no report and returns a done chair; `fixingSeats` writes `verdict: fixed` and calls the gate itself. The real chairs of D6 must write their output file to end done, and their report wording is whatever the real fixer writes. The record does not say whether rows asserting "no report" or a specific verdict keep or change those assertions.

7. **LOW — D3 × D6: the record doesn't say what provider config dir the recording run uses.**
   Replay uses a temp tree; recording needs the operator's real, logged-in config dir, which puts `~/.claude/projects` paths and registry content into the recording. The record should say recording uses the real dir with it held as a placeholder (ties to the "strip anything secret" constraint).

8. **LOW — D4 × D7: the OS skip reaches the moved rows.**
   `TestFinalizeQueue_*` rows that run on any OS today would skip on a non-Linux host after the move; the record doesn't mention it.

9. **LOW — D2 recorder × D6 conflict-resolved: an agent `git add` is neither recorded nor refused.**
   It changes the index, not a ref, so it slips past the recorder; today's resolver stages itself, so no break yet.

**Pairs checked**
- D2 × D3 (hook commands run the `lym` path the test hands the world) — held.
- D2 × D4 (stamp time vs replay clock) — broken (F1).
- D2 × D4 (effects triggered only by tmux calls vs events polled each tick) — broken (F2).
- D2 × D5 (which hook commands replay runs vs exemption bound) — broken (F3).
- D2 × D5 (tier0 reader over payloads without stamps; corpus already does this) — held.
- D2 commit effect × D6 fixer-fixed (committer from the test) — held.
- D2 recorder refusal × D6 conflict-resolved (agent staging) — weak (F9).
- D3 × D1/D6 (seams only via `NewWithSeams`; world and recording tests use it) — held.
- D3 × D3 criterion — broken (F5).
- D3 config dir × D6 recording — under-specified (F7).
- D4 × D6/D7 (strict matching across fixtures) — broken (F4).
- D4 clock × D7 queue code on the real clock (only the runner's clock is replaced) — held.
- D4 "out of answers ends at deadline" × strict unanswered failure (reads re-answered from latest) — held.
- D4 OS skip × D7 — LOW (F8).
- D5 tier1 × D7 rows stay tier1 — held.
- D6 fixture data in the kit × D7 queue hub conflict/gate — held, conditional on Open risk 3.
- D6 × D7 fixer outcomes vs row assertions — open (F6).
- D7 default empty world × D4 unanswered-call failure — held.
- D8 × PATTERN changes × D3/D5 — held.
- D9 × Scope "Out" — held.
- Constraint "tier3 operator's call" × D6 — held.
- Constraint provider-seam scan × D1 — held.
- Constraint testkit bans × D2 committer / D5 exemption — held (subject to F3).

**Tool calls**
- grep `wait.go` for per-tick reed calls, and `claudeengine` for stamp `at` use and hook printf commands — context lacked whether ticks call reed and whether the stamp time is read.
- sed `signals.go` stamp-to-signal code and `settings.go`'s Stop hook builder, and grep for `signal.At` readers in shuttleengine — confirmed the time comparison and found the creel delivery and waiter hook commands.
