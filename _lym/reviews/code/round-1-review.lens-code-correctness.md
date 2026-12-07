```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff changes with concrete inputs.

**What I ran**
- `startPiecer`, `nudgeWait := timeout / 2`:
  - `piecer_timeout_min` = 10 gives `5m0s`: correct.
  - = 1, the smallest value config accepts, gives `30s`: correct.
  - = 120 gives `1h0m0s`, which `--timeout` (`DurationVar`) parses: correct.
  - = 180 gives `1h30m0s`, longer than the tool's one-hour ceiling: wrong (F1).
- `fmt.Sprintf(verb.how, PairDir, slug, nudgeWait)` on verbs that never use `%[3]s` (resume, respawn, goto, hold): fmt checks for extra arguments only when no verb uses an explicit index, so no `%!(EXTRA` text appears. Correct.
- Nudge verb wording against `postCmd`:
  - `--wait-reply --timeout 5m0s <agent> "<text>"` is a valid form.
  - A reply is printed under `reply`.
  - A timeout goes through `runVerb` and `ErrWaitTimeout`, printing "no outcome arrived before the timeout of 5m0s" with `ExitWaitTimeout`.
  - An unanswered message exits 1 with a note, and a returned one exits 5 with a note.
  - A refused post, such as one to an unknown receiver, is refused at once.
  - The wording "prints its reply, or that none came within …" holds. Correct.
- The post now expects a reply (side effect): wrong in effect (F3).
- `PiecerPrompt` with `ReadForEngine`:
  - engine "claude" or "codex": the block is written in place, and the header comment is kept as it stands. Correct.
  - engine "" would fail with the no-engine refusal, but `startPiecer` always passes `EngineName(choice)`, never empty. Correct.
  - A hub copy of the stencil that is older and lacks the include reads the same as before. Correct.
- Stencil text filled after the expansion, such as the stop line, is not scanned for includes. Correct.
- Time left to the piecer after one full wait: about half its timeout, less launch time; a second nudge or a slow launch reaches the deadline. Degraded (F2).

**Findings**

1. **MEDIUM, design.** `internal/dobbyengine/piecer.go:330`: for `beam.piecer_timeout_min` above 120 the nudge wait passes the one-hour foreground ceiling.
   The stencil's engine block caps the tool at 3600000 ms (`contracts/stencils/engine/claude/foreground-timeout.md`), and `BASH_MAX_TIMEOUT_MS` is one hour (`internal/shuttleengine/claudeengine/doc.go:306`).
   The tool then kills `creel post` before it times out, so the verb prints neither a reply nor "none came", and the stated contract fails.
   `LoadConfig` sets only a lower bound on the key (`internal/dobbyengine/config.go:288`).
   Fix: cap `nudgeWait` below one hour, for example `min(timeout/2, 55*time.Minute)`, or bound the key.

2. **LOW, design.** `internal/dobbyengine/piecer.go:330-331`: the nudge waits half the piecer's whole deadline, and the deadline also counts launch and skill-load time.
   `PiecerSpec`'s `Timeout` is a wall-clock limit on the whole run (`internal/shuttleengine/spec.go:154`).
   A nudge that waits its full time leaves less than half to act, and a second nudge ("nudge it again only for something new", `beam-template-piecer.md:35-36`) reaches the deadline.
   The stop then goes to the orch as a timed-out piecer instead of being settled.

3. **LOW, design.** `internal/dobbyengine/piecer.go:81`: `--wait-reply` marks the post as expecting a reply.
   Evidence: `internal/creelengine/doc.go:131` ("`post --wait-reply` implies it") and `internal/creelcli/cli.go:357`.
   A nudge that only "tells it to carry on" now makes creel's chase timer press the run's agent for a reply (`internal/creelengine/chase.go:276`).
   This holds after the piecer has timed out or ended too, which the old bare post never caused.

Tool calls:
1. Read `internal/dobbyengine/config.go:230-300` for an upper bound on `beam.piecer_timeout_min`, and grepped `internal/shuttleengine` for idle or stall kills of a blocked session. My context had only grep hits for the config key, and no bound check.

I created no throwaway repositories.
