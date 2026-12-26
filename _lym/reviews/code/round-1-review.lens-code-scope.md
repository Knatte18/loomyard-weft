```yaml
lens: code-scope
outcome: reported
```

Task: review the code-scope lens of burler Code-Review round 1 for `groundwork-dossier`, tracing the diff `ebf2973cc..HEAD` to the goal points of the decision record, read-only.

The answer key is a decision record alone. It has no plan and no `Added after Discussion` entries, so the decisions are the points under `## Goal`.

**Decisions (my numbering, paraphrased)**
- G1: a new `darn` profile, `groundwork`.
- G2: the run lands no code and commits no report.
- G3: the entry becomes a note of the built-in type `dossier`, whose body is the whole report, as `motif` does with a Sketch.
- G4: the operator or the orch hears that it is done.
- G5: the line between `research` and `groundwork` goes into `lym board entry-types` and the profile descriptions.
- G6: the two profiles share the study instructions, and only where the report goes differs.
- G7: triage and the autonomy module neither make a task of a dossier nor remove one.
- G8: on a yes, a project or task carries the conclusion and a pointer, and the dossier stays until that work is done.
- G9: on a no, the dossier is deleted.
- G10: the report states feasibility and its basis, what the work needs, the largest risks, and whether the idea suits a goal project.

**Per change, the decision it traces to**
1. `internal/runprofile/{runprofile.go,template.yaml,doc.go}`, the profile and its settings: G1, G2, G5. Code-Review rounds of 0 follow from G2, since there is no code diff to review.
2. `internal/darnengine/{config.go,template.yaml,spec.go}`, the `dossier` key, report passage and dossier path: G2, G3, G6.
3. `contracts/stencils/darn/darn-fragment-dossier.md`: G2, G7, G10.
4. `darn-fragment-study.md`, split out of `darn-fragment-report.md`: G6. `stencils.go` and the `darn-template-write.md` comment are forced.
5. `contracts/recipes/darn-recipe.yaml`, the Dossier-File row and the entry gates on PR-Review and Finalize: G2, G3.
6. `internal/loomshed/dossierfile.go`, `shedrecipe/entries_dossierfile.go`, and the registry, recipe, `loomcli` and `loomengine` wiring: G2, G3. `interruptpolicy.go` and `reportengine/timingspans.go` are forced by the new row.
7. `internal/boardengine/dossier.go`, `config.go`, `labels.go`, `runlock.go`, and the `board.go` and `sketch.go` guards: G3, G7. Generalising `withUserType` to `withBuiltInType` is forced by its second caller.
8. `boardengine/recur.go`, refusing `recur` on a dossier: G7, since a recurring note files tasks.
9. `boardengine/render.go`, the dossier section: G3, by parity with the Sketch.
10. `dobbyengine/{landnotice.go,passes.go}`, `battencli/dobbyreads.go` and the `hubevents/event.go` comments: G4.
11. `orch-role.md` and `autonomy-kind-notice.md`: G4, G7, G8, G9.
12. Triage and tidy exclusions: G7. These are in `dobbyengine/{triage.go,triageagent.go}`, `beamcli/{dobbytriage.go,dobbyautonomy.go}`, `autonomyengine/{tidy.go,module.go}`, `boardcli/triagestart.go`, `beam-triage-spec.md` and `beam-template-board-tidy.md`.
13. `contracts/specs/board-entry-types-spec.md`: G5, G7, G8, G9. The pointer in `boardcli/picklists.go` is forced.
14. `fabriccli/roleguard.go`, bench pairs for a `groundwork` writer: G6, since a `research` writer already has them.
15. `viewcli/records.go`, listing the dossier among a run's records: G3, by parity with a motif run's record. This is the weakest trace.
16. `loomcli/pusher.go`, moving `startRunPusher` out of `wiring.go`, and the ratchet entry in `cmd/lym/filelength_test.go` lowered from 1407 to 1396: forced by `PATTERN-file-length`, because change 6 adds lines to a file on the ratchet.
17. README, `docs/overview.md`, package `doc.go` files, glossaries and tests: forced by the changes above.

**Per decision, the changes that build it**
- G1: 1
- G2: 1, 2, 3, 5, 6
- G3: 2, 5, 6, 7, 9, 15
- G4: 10, 11
- G5: 1, 13
- G6: 2, 4, 14
- G7: 3, 7, 8, 11, 12, 13
- G8: 11, 13
- G9: 11, 13
- G10: 3

No decision is unbuilt, and no change is without a trace.

**Findings**

None. I weighed two candidates and dismissed both:
- `internal/viewcli/records.go`: no goal point names the view. I accept it as G3's "as `motif` does", because the view already lists the motif run's record.
- `internal/fabriccli/roleguard.go`: no goal point names bench pairs. Without the change, though, the two profiles would differ in more than where the report goes, which G6 rules out.

All of this rests on reading. I ran no gate, build or test, created no throwaway repository and changed nothing.

**Tool calls**
1. One `grep` over `internal`, `contracts`, `plugins`, `docs/overview.md` and `README.md` for text on `research` profiles, studies and benches. My context had no repository-wide view of where the `research` profile is described. The non-test matches showed no further place that G5 or G6 required the diff to change. `docs/overview.md:2981` ties its statement to `darn.report_dir`, so it still holds.
