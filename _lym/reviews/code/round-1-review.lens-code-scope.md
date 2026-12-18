```yaml
lens: code-scope
outcome: reported
```

**Decisions** (no plan; the board entry's `## Goal` → `## Idea` is the measuring stick; the record holds no `Added after Discussion` entries):
- G1: the answerer hands a question asking for an operator-only step on to the orch and never answers it.
- G2: lym files that step on the board as a `user` note naming the exact command.
- G3: lym closes that note once the step shows done, such as an approval that now passes.
- G4: a run held at a writer's row with no agent turn for a stated time reaches the chase and the knock-off, as other stalls do.

**Per change:**
- C1 — answerer stencil (`contracts/stencils/autonomy/autonomy-answerer.md`): new hand-on case + never-answer rule → G1; `operator_step` verdict key → G2.
- C2 — `answererVerdict.OperatorStep` + `takeUpStep` call on the escalate branch (`internal/relayengine/answerer.go`) → G2.
- C3 — `internal/relayengine/stepnote.go` (new): `takeUpStep`/`payStep`/`fileStepNote`/`askedStep` record and owed-note retry → G2; `settleSteps`/`runMovedOn` → G3.
- C4 — `relayRecord.Steps` (`relay.go`) → forced by C3.
- C5 — `RunStatus.Row`/`HistoryLen` (`relayer.go`) filled in `pairRunState` (`internal/beamcli/dobbyrelay.go`) → G3 (the run-moved-on reading's input).
- C6 — `internal/relayengine/usernote.go`: `closeUserNote` + `userNoteDone` → G3; extraction of `userNoteStands`/`upsertUserNote`/`boardEnvelope` out of `fileUserNote` → forced by C3, which reuses them (no unrequested scope).
- C7 — `Tick` step `settleSteps` (`mailbox.go`) + its doc line → G3.
- C8 — `contracts/orchrole/orch-role.md` paragraph → G1 (the orch must know the handed-on question and not answer it with "wait"); forced rule-document edit of C1/C3.
- C9 — doc edits (`doc.go`, `relayer.go` `Deps.RunState` doc, `mailbox.go` Tick doc) → forced by C3/C7.
- C10 — tests: `answerer_test.go` scenario (G1/G2/G3); `held_test.go` `boardNotes` set-status case and `relayer_test.go` `verb` field → forced by the new test.

**Per decision:**
- G1: C1, C2, C8.
- G2: C1, C2, C3.
- G3: C3, C5, C6, C7 — built with a substitute reading ("the run left its row/history length, or left the dobby") in place of checking the step itself; `_lym/landing/summary.md` "Design decisions" states and justifies it (no lym verb reports whether such a step was taken; `lym tenter --help` lists only approve/events/freeze/init/run, no status or check verb). Whether that substitute closes correctly is the correctness lens's matter, not scope.
- G4: no change builds it. The summary's "Design decisions" states the existing stalls already cover it: the idle stall for a held writer with no open question (a held wait marker is no live wait under `battencli/wire.go` `readAgentActivity`, so the quiet condition holds and the idle stall opens), and the question stall for a handed-on question (creelengine counts a program-held question with a Fallback as open). The existing code bears that out (`dobbyengine/doc.go` idle-stall and chase rules); the quiet window is `notice_quiet_min: 30` in `contracts/recipes/batten-recipe.yaml:85`, consistent with the Seen run getting nothing within 30 minutes (the idle stall would only just open, the chase comes `beam.halt_chase_min` after). The omission is stated and grounded, so it is no scope finding.

**Findings:** none. Every change traces to G1, G2 or G3 or is forced by a traced change; G4 is stated in `_lym/landing/summary.md` (Design decisions) as covered by the existing idle and question stalls, and the code bears that out.

Tool calls:
1. grep of `contracts/*.yaml` / `internal/dobbyengine/config.go` for the quiet-window and chase defaults — needed the stated time to judge whether existing stalls cover G4; my context lacked the default value.

No throwaway repository created.
