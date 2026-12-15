```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the decision that asks for it, and checked each decision for a change that builds it.

**Decisions**
- G1, the board entry `## Goal`: keep the start alive across a renewal of the login by a process outside it, and never let the session replace the login or plant a token.
- A1, the `Added after Discussion` entry by the parent on 2026-12-15, which wins over G1. It sets these points:
  - (a) When tenter ends a start because the login was replaced from outside, lym reads that cause.
  - (b) lym halts the run with a reason naming the renewal and `lym loom resume`.
  - (c) The pane line and the halt reason say the same.
  - (d) No policy change, and tenter stays at v0.7.0.
  - (e) No retry loop and no auto-resume.
  - (f) The orch files the tenter feature with ten:orch.

**Changes and what they trace to**
- C1. `internal/tenting/replacedline.go` adds `EndedOnReplacedPath`, and `tenting.go` gains a line in its package doc. Traces to A1(a).
- C2. `internal/shuttleengine/loginreplaced.go` adds `LoginFileReader`, `DeathCauseLoginReplaced`, `ErrAgentDiedOnLoginReplaced`, `deathCause` and `endedOnLoginReplaced`. `wait.go` `finalize` now calls `deathCause`. Traces to A1(a) and A1(b).
  - The move of the API-error stall reading into `deathCause` is forced by C2: it is where the precedence between the two causes is decided.
- C3. `claudeengine/loginrenew.go` adds `LoginFile` and its interface assertion. Forced by C2, which needs the engine to name its login file.
- C4. `internal/shedadapters/multillm.go` `diedError` wraps `ErrAgentDiedOnLoginReplaced`. Traces to A1(b).
- C5. Doc comments in `shedadapters/doc.go`, `multillm.go` (`mapOutcome`, `writerExit`), `shuttleengine/doc.go` and `run.go` (`Result.DeathCause`). Forced by C2 and C4, which make those comments stale.
- C6. Tests: two new rows in `wait_test.go`, `loginFileEngine` in `fakes_test.go`, and one new row in `multillm_test.go`. Forced by C1, C2 and C4.
- C7. `cmd/lym/filelength_test.go` lowers the ratchet for `wait.go` from 2155 to 2153. Forced by C2: wait.go shrank by two lines, and PATTERN-file-length requires the entry to be lowered as the file shrinks.
- No change traces to nothing.

**Decisions and the changes that build them**
- G1: no change. A1 narrows it and wins, so this is no finding.
- A1(a): C1, C2 and C3.
- A1(b): C2 and C4, but only for seat-table producers that go through `diedError`. Other producers that map a died run are not covered (Finding 1).
- A1(c): no change (Finding 2).
- A1(d): met. No change touches `grants.yaml` or `go.mod`; the diff pieces cover only `cmd/lym`, `shedadapters`, `shuttleengine`, `claudeengine` and `tenting`.
- A1(e): met. `ErrAgentDiedOnLoginReplaced` is not matched in `shedtransient.Class` (`internal/shedtransient/shedtransient.go:48-63`), and the diff adds no retry.
- A1(f): orch work, nothing for the diff to build.

**Findings**

1. **MEDIUM · scope** — `internal/shedadapters/multillm.go:241` (`diedError`)
   - Summary: A1(b) asks lym to halt the run with a reason naming the cause, but only the seat-table producer reads `DeathCause`. Other tented sessions still end without it:
     - The Bouncer judge's death wraps bare `ErrAgentDied`.
     - Burler review and fix retry a died attempt once, then fail with "two consecutive died/timeout outcomes".
     - The webster master's death is `MasterDiedError`.
     - A weaver strand's death reads "the strand died before it wrote its report".
   - Evidence:
     - `internal/shedadapters/bouncer.go:1064` (`judgeDiedError`)
     - `internal/shedadapters/burlerreview.go:482-498`
     - `internal/shedadapters/burlerfix.go:336`
     - `internal/websterengine/runlevel.go:865-869`
     - `internal/weaverengine/strand.go:268-269`
   - The change description names only the seat-table producer and does not mark the others as left out.

2. **MEDIUM · decision** — `internal/shuttleengine/loginreplaced.go:22-24` (`ErrAgentDiedOnLoginReplaced`)
   - Summary: A1(c) says the pane line and the halt reason say the same, and no change builds that.
     - The only pane line is tenter's own: "a process outside the start replaced, removed or renamed &lt;path&gt;, a read-only path or pin, so its mount no longer holds; the start is ended; check the entry at &lt;path&gt;…". It names neither a renewal by another session nor `lym loom resume`.
     - The halt reason names both.
     - lym writes no line to the pane, and the summary does not say how A1(c) is met.
   - Evidence:
     - tenter v0.7.0 `cli/watch_linux.go:220-222` and `cli/command.go:487-488`
     - `loginreplaced.go:22-24`
   - Whether tenter's own line is enough for A1(c) is the parent's call. The fix defers this finding to the run's parent.

I made no tool calls and created no throwaway repository.
