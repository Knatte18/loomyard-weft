# Support log — recorded-llm-session-standin

## Interview

Autonomous run: no operator answered; every pick below is the writer's, recorded in the question ledger.

### Turn 1 — the board and the rules

Read the entry, the board, `lym loom peers`, and the touching entries `ghrec-first-recording` and
`machinecli-real-kwinplace-test`; no `Decision for recorded-llm-session-standin:` note exists.
Read `PATTERN-test-stand-ins`, `PATTERN-test-speed`, `PATTERN-test-isolation`, `PATTERN-shuttle-provider-seam`
and `docs/research/no-fake-other-modules.md`.
The PATTERN asks for an LLM stand-in below the engines and tmux, recordings with sources, a `tier0` reader test
and `tier3` contract tests.

### Turn 2 — exploration, first batch

Three subagents answered how a session runs layer by layer, where the landing queue fakes sit,
and which recorded kits exist.
Findings: `tmuxrec` already replays tmux below `reedengine` through the exported `reedengine.Outside`,
but its session world runs the `shuttlefake` engine with `sleep 3600`;
`ghrec` and `tmuxrec` set the recording shape (one JSON per scenario, source line, placeholders, strict matching);
the queue tests are `tier1` and fake the conflict session with `resolvingShuttle` and the fixer turn with seat fakes.

### Turn 3 — exploration, second batch

Three subagents answered what the Claude engine reaches outside, how the resolver and seats use a session,
and whether the runner's wait loop can replay deterministically.
Findings: the engine's hooks are shell one-liners and hidden `lym` verbs in `settings.json`;
the transcript and registry sit under the provider config dir, read from `$HOME` or `CLAUDE_CONFIG_DIR`;
the session id is minted from `crypto/rand`; `LymBinary` is a package var refusing a test binary;
`mergeresolve` calls `Run` and re-scans markers; `seatengine` calls `StartGated` through `RunnerShuttle`;
the runner's time terms all read an injectable clock.
Checked by hand: `shuttleengines.NewWithSeams` is the one caller-seam entry point, used by the manifest and parity test;
`shuttleengines.RecordReaders` is reached only through a runner's session-end usage recorder, set in loomcli's wiring.

### Turn 4 — design picks

Every question of the ledger was settled by auto-pick, and the three output files were written.

### Turn 5 — lens review

Six forks reviewed the record; every one returned a report. Findings merged across lenses:

- interactions F1, bound-breaker B1, walkthrough F4 (hook stamp time against the replay clock): fixed,
  D3 adds a stamp-time variable and D4 stamps replayed hooks from the replay clock.
- interactions F2 (effects fire only on tmux calls): fixed, D4 fires an effect at its call or its offset.
- walkthrough F3 (no recorded time in the call format): fixed, D1 and D4 add an offset beside each call and effect.
- existing-paths F1, interactions F3 (creel hook commands with bare `lym` and a day-long waiter): fixed,
  D2 runs only the session-reading hook commands, D5's bound names them.
- walkthrough F2 (hooks that append nothing to the events file go unrecorded): fixed, D3 adds a capture step
  used only while recording, D2 takes every invocation from it.
- bound-breaker LOW (stamp and payload lines interleave): fixed, one capture file per invocation.
- walkthrough F1, existing-paths F4, interactions F4 (identity values beyond paths differ between fixtures): fixed,
  D4 binds every value lym chose as a placeholder and leaves launch-shaping config to the scenario's config.
- existing-paths F3, bound-breaker M3 (`NewWithSeams` takes no worktree; manifest fills seams): fixed in D3.
- existing-paths F2 (`$HOME` readers and `RecordReaders`): fixed, D3's seam covers every home reader,
  and D1 states the world sets no session-end recorder.
- existing-paths F5, bound-breaker M2 (payload paths unbound): fixed in D4.
- bound-breaker M4, interactions F9 (index changes and commits during a merge): fixed, D2 refuses both;
  D6 states the conflict session neither stages nor commits.
- interactions F5, leanness 8 (D3 criterion unrunnable and redundant): fixed, an assertion in existing launch tests.
- interactions F6, walkthrough F6 (row assertions against real reports): fixed in D7.
- interactions F7 (recording's config dir): fixed in D3.
- interactions F8 (OS skip reaches the rows): fixed, D7 states it.
- bound-breaker LOW (exemption runs `sh`): fixed in D5.
- bound-breaker LOW (out of answers may end died): fixed, D4 and its criterion say "ends, not hangs".
- bound-breaker LOW (advisors interleave calls): fixed, D6 records a chair-alone table and bounds out advisors.
- walkthrough F5 (no construction for the empty world): fixed in D1.
- leanness 1, 2, 3, 4, 6, 7: fixed, the Rationale sentence, the Scope list, the assumption bullet,
  two Constraints and two Notes bullets cut or trimmed.
- leanness 5 (unchanged overview lines with background-only changes): fixed, D8 states each background edit
  and which overview lines stay; the bullets stay, since the spec lists every entry a design changes.
- board-scope LOW (D9 against the inventory's sweep): fixed, D9 ties the note to the sweep step.

## Rejected alternatives

- **Extend `tmuxrec` itself with provider effects.**
  Rejected: `tmuxrec`'s recordings serve reed-level worlds with no provider; mixing kinds there blurs its boundary.
  `llmrec` builds on it instead.
- **Stand in at the `shuttleengine.Runner` seam, answering `Run` and `StartGated` from recordings.**
  Rejected: that fakes `shuttleengine`, a repository module, which the PATTERN bars.
- **Write `events.jsonl` lines directly from the recording.**
  Rejected: the stamp line is lym's own hook glue output, so writing it by hand is a stand-in for a module;
  running the run's own hook commands keeps it real, at the cost of `tier1`.
- **Replay the agent's shell commands.**
  Rejected: it runs arbitrary recorded shell in tests; effects (writes, commits) are recorded instead.
- **Keep recordings beside each consumer.**
  Rejected: the kit's `tier0` reader test must see every recording, which needs them in the kit.
- **Pin the prompt's stencil digest and refuse a replay on mismatch.**
  Rejected: every stencil edit would force a billed `tier3` re-record; the bound is stated instead.
- **Record Codex too.** Rejected: no consumer of this task runs Codex.
- **Run the replay on the real clock so hook stamps agree with it.**
  Rejected: sleeps would wait out the runner's one-second poll floor and its holds, against `PATTERN-test-speed`.
- **Fix every identity value per scenario, as `tmuxrec`'s world does.**
  Rejected: the queue hub and the issuing module's fixture cannot share a shortname, slug and layout;
  binding them as placeholders lets one recording serve both.
- **Replay only the hooks whose payloads the events file holds.**
  Rejected: the after-edit and after-tool hooks write state the run reads; a capture step records them all.

## Review rounds

### Round 1

The review raised twenty findings; F18 (the peer run `fabric-core-merge-landing`) and F19 (the operator's approval
of the `tier3` recordings) are decisions held by the parent.
The rest were fixed in the record:

- F1, F11: replayed hooks reach a `lym` first on the spawn's `PATH`; the spawn's environment is stated;
  the stamp-time variable joins the Claude engine's scrub.
- F2, F10: the runner takes a run-id source and routes its input sleeps through its clock (D3).
- F3, F15: `fixer-fixed` commits its edit; the culprit rows take the scenario's gate, model and turn limit (D6, D7).
- F4: the recorder takes only the session's own provider files and refuses a secret at save (D3, Constraints).
- F5: recording-backed tests sit in files compiled only on the recordings' OS (D4, D7).
- F6, F7, F8: the Stop command replays whole; the root comparison leaves out the run directory and git's;
  effects take their snapshot's position (D2).
- F9: derived forms are bound by the engine's own rules (D4).
- F12, F17: the `tier0` test runs the payload readers; replays move into the issuing modules;
  `mergeresolve`'s recording runs over a real fabric; the queue hub's fit was checked.
- F13, F14: a fourth scenario, `fix-review-rejected`, answers the fix review; the spent rows keep a counting wrapper.
- F16, F20: D8 covers the background's general rule; D3 bounds the capture step's settings change.

The fixer's self-check then corrected its own fixes: the index-change definition admits a merge's index,
the provider-file bound leaves other files out in place of failing the save, the secret check is named,
the fix review's scenario rejects so the rows keep their halt, and D7 places the no-attempt and default-seat rows.

## Question ledger

- Q1 — Where does the stand-in sit? Auto-pick: a new kit `llmrec` below the engine and reed, on `tmuxrec` (D1).
- Q2 — How do hook events reach `events.jsonl` in replay? Auto-pick: run the run's own hook commands
  with recorded payloads, save creel's mail hook and idle waiter (D2),
  which makes replay `tier1` with a bounded `os/exec` exemption (D5).
- Q3 — How do the agent's tool effects replay? Auto-pick: worktree writes and single-parent commits as recorded effects,
  commits through a test-supplied committer; shell commands never replayed (D2).
- Q4 — What engine seams does replay need? Auto-pick: session id, `lym` path, provider home and config dir,
  process reads, stamp time and a recording-only capture step, through a `shuttleengines` entry point
  that takes the worktree (D3).
- Q5 — How strict is matching, and what clock? Auto-pick: `tmuxrec`'s strict matching over placeholders for every
  value lym chose, no prompt-content match, one clock that follows recorded offsets and advances on sleep (D4).
- Q6 — Which scenarios, recorded where? Auto-pick: `conflict-resolved` in `mergeresolve`, `fixer-fixed`,
  `fixer-spent` and `fix-review-rejected` in `landingshed`, fixture data and config in the kit (D6).
- Q7 — Which rows move? Auto-pick: every session-turn row of the finalize queue test file; other packages' fakes go to
  one board note (D7, D9).
- Q8 — Engines covered? Auto-pick: Claude only.
- Q9 — Who runs `tier3`? Fact from `PATTERN-test-stand-ins`: the operator, asked through the parent;
  recorded as a constraint and an open risk.
