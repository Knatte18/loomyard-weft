```yaml
lens: code-scope
outcome: reported
```

My task was to trace each change in the diff to the board entry's `## Goal` points and report scope findings.

**Goal points** (the decision record holds only `## Goal`; there are no `Added after Discussion` entries):
- G1: drive the real `kwinplace.Spawn` from the machinecli tests through a wrapper that records each call and passes it on.
- G2: run that test at tier1, with a `lymbin`-built `lym` and a hub fixture, possibly on `hubforge`.
- G3: add a test opener that answers placing true without a real Konsole.
- G4: drop the hand-written stand-in for `kwinplace.Spawn` and for OpenWindow's answer.

**Changes, and what each traces to**
- C1: `kwinplace` gets the `Session` type, `ThisSession`, and `PreLaunch`/`OpenWindow` as methods, with `doc.go` and `prelaunch_test.go` updated (`internal/kwinplace/prelaunch.go:34-82`). Forced by G3: the opener needs the real `OpenWindow` to decide from another session's facts.
- C2: the callers in `internal/machinecli/cli.go:125`, `internal/reedcli/retile.go:45` and `internal/reedcli/window.go:38`. Forced by C1.
- C3: `termwindow.Konsole(program)` (`internal/termwindow/termwindow.go:96-99`). Forced by G3: it builds the Konsole launcher over a program that is not Konsole.
- C4: the `kdekit` package with `Session`, `Opener`, `Names`, `Embedded` and the `neve-plasma6-wayland.json` recording. Builds G3.
- C5: kdekit's tier0 test over every recording, its tier3 contract test and its `TestMain`. Forced by G3: PATTERN-test-stand-ins requires a tier0 run and a contract test for an outside stand-in, and PATTERN-test-isolation requires `tmuxkit.Main`.
- C6: the kdekit line in `docs/overview.md:2131-2132`. Forced by C4, which adds a kit the doc lists alongside the others.
- C7: `start_integration_test.go`, the tier1 test over `hubforge` and `lymbin` with a wrapper around `kwinplace.Spawn`. Builds G1 and G2, and uses G3.
- C8: `start_test.go` removes the `handPlacement` stand-in, the `startCalls.handOffs` field and the old tier0 test. Builds G4 for the Spawn half.
- C9: the `hubFixture.path` and `primeName` fields and `prime()` (`start_test.go:49-81, 128-154`). Forced by C7, so that `newStartDeps` can run over a hubforge hub.
- C10: commit `ac8a15abd` re-breaks comment lines in `start_integration_test.go` and `kdekit.go`. Forced by C4 and C7, since it only changes comments those files add.

**Goal points, and the changes that build each**
- G1: C7.
- G2: C7.
- G3: C3 and C4, with C1 and C5 supporting.
- G4: C8 covers the Spawn stand-in. The OpenWindow-answer half is partial (finding F1 below).

No change traces to nothing, and no commit in the range carries a `Pattern-Departure:` trailer.

**Findings**

- F1. MEDIUM, `scope`, `internal/machinecli/start_test.go:184-188` (`newStartDeps`' `terminal`).
  The board entry says the start tests hand-write a stand-in "for OpenWindow's answer", and G4 asks for it to be dropped. The diff removes only the placing-true answer.
  `newStartDeps` still hand-writes OpenWindow's answer, `return 0, false, nil`, and every other start test uses it. That seam is filled in production by `kwinplace.ThisSession().OpenWindow` (`cli.go:125`).
  The summary keeps it on purpose: "Its terminal never places, so no other start test reaches the hand-off." The record carries no `Added after Discussion` entry that narrows G4 to the placing-true case.
  Evidence: decision record Goal, `## Seen` ("a stand-in for `kwinplace.Spawn` and for OpenWindow's answer") and `## Idea` ("then drop the hand-written stand-in"); `start_test.go` diff, hunk at line 182, which leaves the terminal stub in place.
  Possible fix: have `newStartDeps`' terminal answer through `kwinplace`'s real opener over a recorded session that does not place, or over a non-Konsole launcher. Otherwise the parent rules that G4 covers only the placing-true case.

Tool calls:
1. `git show --stat ac8a15abd`: the diff pieces merge every commit together, so my context could not show which files that commit touched.
