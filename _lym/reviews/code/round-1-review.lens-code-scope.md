```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to the Goal points of the board entry.

**Decisions.** The record has no `Added after Discussion` entries, so the decisions are the four Goal Idea bullets:
- **G1:** the relaunch after `StrandExited` resumes `State.SessionID` through `resumeOrch` and keeps the conversation.
- **G2:** it launches fresh only where a resume is refused, as `launchOrch` already does.
- **G3:** the exit note still joins the restart prompt.
- **G4:** the one-minute guard against a relaunch loop stays.

**Changes, each traced to a decision:**
- **C1** (`internal/orchcli/watch.go:202`): `relaunchAfterExit` passes `fresh` false to `restartForWatcher`. Traces to G1, and to G2 through `launchOrch`'s existing `ErrNoTranscript` fallback (`start.go:905-915`).
- **C2** (new `internal/orchcli/launchnote.go`; `start.go:906`, `start.go:920`, `start.go:933-938`): the `launchNote` type with `onResume`, `forResume` and `joinNote`, plus `resumeOrch` joining the note to the restart prompt. Traces to G3.
- **C3** (`start.go:697`, `start.go:770`, `start.go:816`, `start.go:840`; `watch.go:210`, `watch.go:307`): the `launchNote` parameter threaded through `startOrch`, `renewOrchAccount`, `relaunchOrch`, `relaunchStrand`, `restartForWatcher` and the `relaunch` closure. Forced by C2.
- **C4** (`watch.go:197`, `watch.go:310-317`, commit 380982a1e): `relaunchAfterExit` takes `slug` as a parameter, and the closure reads `beamSlug` at each relaunch. Forced by C8, since it lets the tier-0 harness drive `relaunchAfterExit` without a worktree list. Not a decision of its own, but it is the smallest change that makes the test reachable.
- **C5** (`contracts/stencils/orch/orch-template-exit-relaunch.md:5`): drops "relaunched you from your last handoff". Forced by C1, which made that text false for a resume. No other rule in the stencil changed.
- **C6** (`internal/orchcli/doc.go:80-81`; `internal/orchengine/doc.go:268-271`; `internal/orchengine/restart.go:3`, `restart.go:42`): the docs now describe the resume. Forced by C1, whose old descriptions they made stale.
- **C7** (`cmd/lym/filelength_test.go:48`): the ratchet entry for `start.go` goes from 1043 to 1041. Forced by C3's shrink under `PATTERN-file-length`.
- **C8** (new `TestRelaunchAfterExit_ResumesTheSessionWithTheExitNote`, `start_test.go:905-948`): forced by C1 and C2, since it pins G1, G2 and G3.
- **C9** (`start_test.go:879`): the call now passes `launchNote{text: tt.note}`. Forced by C3.

**Decisions, each traced to the changes that build it:**
- **G1:** C1, with C8 as its test.
- **G2:** C1, reusing `launchOrch`'s `ErrNoTranscript` fallback. A refusal found only after the start reaches the watcher's existing Fresh restart (`restart.go:59-62`, `restart.go:72`).
- **G3:** C2, with C8 as its test. It is built only partially; see finding F1.
- **G4:** no change needed. `strandNotLive`'s `exitRelaunchMinUptime` check is untouched (`restart.go:161-166`). Nothing traces to no decision.

## Findings

**F1: MEDIUM, class scope.** Location: `internal/orchcli/watch.go:305-309`, the `relaunch(true)` closure that becomes `OrchRestart.Fresh`.

G3 is built only for the resume and the pre-start no-transcript fallback. G3 says the exit note still joins the restart prompt, and G2 says a refused resume launches fresh.

Some resumes are refused only after the session starts, when `RefusedResume` reads the first turn end (`internal/orchengine/restart.go:59-62`, `restart.go:72`, `restart.go:81`). That relaunch after an exit goes through `Fresh`. `Fresh` is `restartForWatcher(st, true, launchNote{})` (`watch.go:307`), and that empty note joins nothing.

So in that path the orch comes back fresh with no exit note, and it never tells the operator how to end the beam or the hub. Before this change every relaunch after an exit carried the note, because the relaunch was always fresh with the note.

The change description admits the gap under its "Design decisions" heading (`_lym/landing/summary.md:32-33`). It is the writer's own claim, not a ruling, and no `## Rulings` entry or `Added after Discussion` entry accepts it.

Fix: the Fresh restart that follows a resumed exit relaunch must carry the exit note. One option is to record in the state that an exit note is owed, so the next fresh launch joins it. Otherwise, defer the gap to the parent for a ruling.

Outside my lens: under G1, the session should pick up changed skills, but the resume runs with `SkipSkillLoadTurn` true (`start.go:939`). Whether it picks them up is the code-correctness lens's question.

Tool calls: none. Throwaway repositories created: none.
