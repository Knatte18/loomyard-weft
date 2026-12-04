```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-premise finding (F1, F5, F6, F7).

Findings I left unchecked: none of the set findings. F2, F3, F4, F8 and F9 do not rest on a set, so they are outside this lens.

**BLOCKING: the F1 fix misses two other ratchet files that cards edit**
- Changed text: card 4's new "File length" bullet names only `internal/loomcli/wiring.go` and `internal/sheddriver/drive.go`. Card 8's names only `dobbydeps.go` and `loop.go`.
- Problem: rerunning F1's search, ratchet files matched against the symbols each card edits, finds two more members.
  - `internal/loomengine/config.go:578` holds `func ApplyAutonomy(cfg Config, autonomous bool) Config`. Card 4 changes its signature to take a `stopclass.Level` and rewrites its body. `config.go` is on `fileLengthRatchet`, but card 4 neither targets the ratchet for it nor says the file must not grow.
  - `internal/landingshed/finalize.go:1057` holds `func (fz *Finalize) configChangeNotice() string`. Card 6 edits it by adding the four keys to `unnamedBeamKeys`. `finalize.go` is on the ratchet, and card 6 does not target `cmd/lym#fileLengthRatchet` at all.
- Evidence: either file's line count changing breaks PATTERN-file-length's test, the same defect as F1.
- Everything else I checked is clear. The other ratchet files in the packages the cards touch (`battencli/arm.go`, `wire.go`, `boardengine/render.go`, `store.go`, `orchcli/start.go`, `orchengine/watcher.go`, `reedengine/lifecycle.go`, `driftengine/verify.go`, `loomcli/checklist.go`, `decision.go`, `landingdeps.go`) hold none of the symbols the cards edit. `decision.go:1731` is `decisionState.preRun`, not `circlingState.preRun`.

**LOW: a sibling "autonomy on" text left beside F7**
- Changed text: card 5's new severe.go file-header line.
- Problem: `internal/dobbyengine/doc.go:336` reads "so does no run having autonomy on". Card 5 edits `doc.go`, but its Intent names only the table wording for that file, so this text keeps the retired level name.
- Evidence: the F6/F7 grep shows `doc.go:336`. The other hits are all covered:
  - `severe.go:265` and `severe.go:734` are inside `severeHalts` and `warnSlackReach`, which card 5 rewrites.
  - `loomcli/driftwiring.go:99-100` is `runAutonomy`'s doc, whose return type card 4 changes.
  - `role-slack.md:20`, `orch-role.md:36`, `role-autonomy.md:5` and `docs/overview.md:1048` are all card 7 targets, and card 7's Intent rewords "autonomy on".

**F5: no finding**
- In `hubgeom`, `TestBeamModes_AFailedReadCostsItsOwnValue` is the only other test that builds a want `BeamMode` literal, and the fix now covers it.
- In `boardengine/beammodes_test.go`, the literals in `TestRenderToDisk_ShowsTheAccounts` (line 42) and `TestRenderToDisk_ShowsTheIntakeRow` (line 120) are partial render inputs, not equality wants, so the new fields leave them correct as zero values.

I created no throwaway repository.

Tool calls:
1. Ratchet list mapped to the cards' packages: my context lacked the full ratchet map.
2. Grep for the edited symbols inside those ratchet files: I needed each symbol's file.
3. Card 7's targets, `BeamMode` literals in tests, and repo-wide "autonomy is on" texts: card 7's file list and the other test literals weren't in my context.
4. The plan's reach into the role texts, and the `boardengine` `BeamMode` test literals: I needed to confirm card 7 covers those role texts and to read the test literals.
