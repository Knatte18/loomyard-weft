```yaml
lens: fix-code-consistency
outcome: reported
```

**Findings**

1. **LOW**, F8's twin left stale.
   - Changed text: the header comment of `contracts/stencils/beam/beam-template-triage-agent.md` now says "where the settlement table's note-to-task row gives the autonomy module the line's notes".
   - `contracts/stencils/stencils.go:758` still says "It opens the cold session a worktree's dobby starts under full autonomy for one `[dobby triage]` line or sweep line."
   - That Go doc comment describes the same stencil and still ties the triage agent to full autonomy, so it contradicts the stencil's header.
   - The review's F8 named only the stencil header and `docs/overview.md:1132`, so the fixer did not touch this site.
   - The reviewer rejected `internal/heddleengine/glossary.md:13,16,17`, which carry the same wording, so I do not list them.
   - Evidence: grep for "under full autonomy" outside `_lym`, `.lym` and `.scratch`.

**Sets I checked and found complete**

- F7: no other `judge_ask_parent` run_settings example sets `true` outside tests. Every `true` hit in `internal/driftengine/reinterpret_test.go` is a "kept" fixture, not documentation.
- F3: `intakeText` is the only `Decide` call that reads `ActionIntake` without cell overrides. The other `Decide` calls with a bare level reading, in `internal/stopclass/cells.go:120`, `internal/dobbyengine/autonomyfold.go:122` and `internal/dobbyengine/triage.go:135`, are shipped-table or per-note decisions, not intake.
- F4: the two callers of `autonomyCellsReader`, `internal/beamcli/dobbyintake.go:34` and `internal/beamcli/dobbytriage.go:41`, both take the new unread behaviour with no signature change.
- F9: grep for `AtHalts` in `internal` finds no leftover references.

**Calls**
1. `grep` for "under full autonomy" across md, go and yaml, to rerun F8's set; my context held only the two named sites.
2. `grep` for `judge_ask_parent` `true` examples, to rerun F7's set.
3. `grep` for `AtHalts`, intake `Decide` calls and `autonomyCellsReader` callers, to rerun the F9, F3 and F4 sets.

No throwaway repositories created.
