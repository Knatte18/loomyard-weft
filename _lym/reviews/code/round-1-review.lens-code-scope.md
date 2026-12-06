```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points in the decision record, which has no `Added after Discussion` entries.

**Decisions (goal points under `## Goal`):**
- G1. Package: `internal/boardengine` tier1 goes from 22 s to a target of 8 s.
- G2. Aim: rewrite the package the way `fabricengine` was rewritten, as the test-time study ranks it.
- G3. How: move the decisions into code that does no I/O, tested as tier0 rows.
- G4. How: few broad tests over one shared rig.
- G5. How: every behaviour the old tests pinned stays covered, at the cheapest tier.
- G6. How: measure before and after, two runs each, and give both in the change description.
- G7. Measurement calls: the runs the orch granted.

**Changes and what they trace to:**
- C1. New `ownerplan.go`; `holdwrite.go`, `ownerset.go` and `registrysetter.go` shrink to load, save and push; one shared `boltSkipError`. Traces to G3 and G2.
- C2. New `ownerplan_test.go` with tier0 tables; `ownerset_test.go` deleted and its rows folded in. Traces to G3 and G5.
- C3. `holdSetterBeforePushHook` becomes the `sync.Map` `holdSetterBeforePushHooks`, plus `takeHoldSetterHook`. Traces to G4 and G1, since it lets the hold tests run in parallel.
- C4. `installReplayers` as a `sync.OnceFunc`, and the top-level tier1 tests made parallel. Traces to G4 and G1.
- C5. Tier1 tests regrouped onto shared hubs (originreconcile, boltreplay, pushreplay, endedset, statuspushed, registrysetter, holdwrite, ownerset), with rows covered elsewhere dropped. Traces to G4 and G1; the dropped rows are justified under G5.
- C6. `TestBoardWrites_UnderTheSkipVariables` and `TestBoltReplay_UnderAReplacedBoardReplayer` split out as the only serial tests. Traces to G4.
- C7. The study's preamble and index entry now record this package's rewrite. Forced by C1–C5 under PATTERN-research-preamble.
- C8. The same two edits also record `internal/fabriccli`'s rewrite (`ts-fabriccli`). Traces to no decision (finding 1).
- C9. Before/after timing tables in the change description. Traces to G6 and G7.

**Decisions and the changes that build them:**
- G1: C3, C4, C5. The target is not met in every run (finding 2).
- G2: C1–C5.
- G3: C1, C2.
- G4: C3–C6.
- G5: C2 and C5, with the dropped-row justifications in the change description.
- G6: C9.
- G7: C9.

**Findings:**

1. MEDIUM, scope.
   - Location: `docs/research/README.md:453` and `docs/research/speed/test-time-remeasure-2026-12-06/report.md:9-12`.
   - Summary: the diff records `internal/fabriccli`'s tier1 cut and tier0 verb decisions (`ts-fabriccli`). That work is not part of this branch: commit `12bd72102` ("Fast fabriccli tests…") is on `main` but is not an ancestor of the review base `94bcd75c9`. No goal point asks for this text and no change in the diff forces it.
   - Risk: `12bd72102` edits the same README line itself, so the two edits will conflict or overlap at landing.
   - Evidence: `git merge-base --is-ancestor 12bd72102 94bcd75c9` answers not-ancestor; `git show 12bd72102 --stat` lists `docs/research/README.md`; diff pieces 001 and 002.
   - Fix: limit both edits to this package's outcome and leave the fabriccli wording to that task's own landing.

2. LOW, scope.
   - Location: `_lym/landing/summary.md`, Time section, lines 77-92.
   - Summary: goal point G1 sets an 8 s tier1 target. One of the two required final runs took 15.6 s, against 7.6 s for the other. The description blames machine load, and backs that only with per-test timings from the two runs; it gives no load-matched comparison.
   - Evidence: `summary.md` lines 81-82 and 88-92.
   - Fix: none for this lens beyond noting the gap; whether 7.6/15.6 s meets the goal is the parent's call.

Tool calls:
1. `git merge-base --is-ancestor` with `git show --stat`, plus the base report preamble: to check whether the fabriccli work the diff records is in this branch's base. My context had only `main`'s log, not the ancestry.

No throwaway repositories were created.
